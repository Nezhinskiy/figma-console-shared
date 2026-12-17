# figma-console-shared

[![figma-console-shared MCP server](https://glama.ai/mcp/servers/Nezhinskiy/figma-console-shared/badges/score.svg)](https://glama.ai/mcp/servers/Nezhinskiy/figma-console-shared)
[![platform: macOS](https://img.shields.io/badge/platform-macOS-blue)](#requirements)

figma-console-shared is a local MCP proxy that runs one [figma-console-mcp](https://github.com/southleft/figma-console-mcp) server and shares it with any number of MCP clients (Claude Code sessions, editors, agents) over Streamable HTTP on `127.0.0.1`. Parallel sessions stop competing for figma-console-mcp's ten Desktop Bridge ports (9223–9232).

> Unofficial companion project. Not affiliated with, endorsed by, or supported by Figma or the figma-console-mcp authors.

## The problem: one figma-console-mcp per client, ten ports

figma-console-mcp is a stdio MCP server: every MCP client that has it configured starts its own copy. Each copy opens a WebSocket server for the Figma **Desktop Bridge** plugin and takes the first free port in the range **9223–9232**. That range holds ten copies. When an eleventh starts (common when you run many agent sessions in parallel), figma-console-mcp 1.40.9 terminates the oldest copy that has run for at least two minutes and takes its port, so an older session's Figma tools stop working; if every other copy is younger than that, the new copy runs without the Desktop Bridge connection instead. You also end up with up to ten Node processes and ten WebSocket servers doing the same job.

## How it works

```
 Claude Code session A ─┐
 Claude Code session B ─┼─ HTTP ─▶ bridge.mjs (127.0.0.1:9240/mcp) ─ stdio ─▶ figma-console-mcp ─ ws:9223 ─▶ Figma Desktop Bridge plugin
 any other MCP client  ─┘
```

- `bridge.mjs` starts a single figma-console-mcp child process over stdio and connects to it as an MCP client.
- It serves MCP over Streamable HTTP. Each HTTP session gets its own lightweight MCP server front-end that advertises the upstream server's name, version, capabilities and instructions.
- Every request from any session (`tools/list`, `tools/call`, …) is forwarded to the one upstream process; progress notifications are routed back to the session that asked, and other upstream notifications are broadcast to all sessions.
- Only one Desktop Bridge port is ever used, so the plugin always connects to the right process.
- If the upstream process exits, the bridge exits too and the supervisor (launchd) restarts both.
- It listens on `127.0.0.1` only. MCP requests on `/mcp` have DNS-rebinding protection (only `127.0.0.1:<port>` and `localhost:<port>` are accepted as `Host`); `/health` answers before that check. Idle sessions are dropped after 24 hours.

## Requirements

- macOS for the bundled launchd service. The bridge itself is plain Node.js, built to run on Linux and Windows too (untested there so far); use your own supervisor elsewhere, see [the FAQ](#does-it-work-on-linux-or-windows).
- Node.js 20.19 or newer on the 20 line, 22.13 or newer on the 22 line, or 24 and later. The locked dependencies require it (`jsdom`, pulled in by figma-console-mcp, declares `^20.19.0 || ^22.13.0 || >=24.0.0`).
- Figma Desktop with the figma-console-mcp **Desktop Bridge** plugin (see the [figma-console-mcp docs](https://github.com/southleft/figma-console-mcp)).
- Optional: a Figma personal access token for the REST-API tools.

## Install

```bash
git clone https://github.com/Nezhinskiy/figma-console-shared.git ~/.local/share/figma-console-shared
cd ~/.local/share/figma-console-shared
npm ci
```

Optionally store a Figma personal access token in a file readable only by you. The bridge refuses to read a token file that group or others can access, and the token never appears in the plist or on a command line.

```bash
(umask 077; printf '%s\n' 'YOUR_FIGMA_TOKEN' > token)
```

Install and start the launchd user agent:

```bash
./install.sh
```

`install.sh` generates `~/Library/LaunchAgents/local.figma-console-shared.plist` from `launchd/figma-console-shared.plist.template`, filling in the folder the script lives in and the absolute path of `node` from `command -v node`. Run `./install.sh --dry-run` to print the generated plist without touching launchd. Re-run `./install.sh` after moving the folder or switching Node versions.

Configuration (environment variables, read by `install.sh` and by `bridge.mjs`):

| Variable | Default | Meaning |
| --- | --- | --- |
| `FIGMA_SHARED_PORT` | `9240` | HTTP port on `127.0.0.1` |
| `FIGMA_SHARED_TOKEN_FILE` | `<install dir>/token` | File with the Figma personal access token (must be mode `600`) |
| `NODE` | `command -v node` | Node binary to run the service with (`install.sh` only) |

For example: `FIGMA_SHARED_PORT=9250 ./install.sh`.

Logs go to `~/Library/Logs/figma-console-shared.log`. Health check:

```bash
curl http://127.0.0.1:9240/health
```

## Connect your MCP clients

First remove any stdio `figma-console` entries (user, project or `.mcp.json`) so clients stop starting their own copies, for example `claude mcp remove figma-console -s user`. Then add the shared server in Claude Code, once for all projects:

```bash
claude mcp add --transport http figma-console http://127.0.0.1:9240/mcp -s user
```

Any other client that supports Streamable HTTP can point at the same URL.

Then open the Desktop Bridge plugin in Figma; it finds the single server on port 9223.

## Self-test

With the service running, open two concurrent MCP sessions, list tools and call `figma_get_status` in each:

```bash
npm run selftest            # port 9240
node selftest.mjs 9250      # another port
```

## Uninstall

```bash
./uninstall.sh
```

This stops the agent and removes the plist. The folder, your token file and the log stay; delete them yourself if you no longer need them. Re-add stdio `figma-console` entries to your clients if you want the old behaviour back.

## Limitations

- **One shared Figma context.** All sessions talk to the same figma-console-mcp process and the same Desktop Bridge connection, so they share one active Figma file, selection and console log buffer. Two sessions working in different Figma files at the same time will step on each other.
- **No authentication.** Any process of any local user that can reach `127.0.0.1:<port>` can use the bridge, and through it your Figma token. Do not expose the port beyond localhost.
- **Restart drops sessions.** When the upstream process or the bridge restarts, clients must reconnect (in Claude Code: `/mcp` → reconnect).
- **macOS only for the installer.** On Linux or Windows run `node bridge.mjs` under systemd, a scheduled task, pm2 or similar.
- Upstream versions are pinned in `package.json`. To upgrade figma-console-mcp, bump the version, run `npm install`, run the self-test, then `./install.sh`.

## How figma-console-shared compares

Compared with figma-console-mcp 1.40.9, the version pinned in `package.json`, on 2026-12-17.

- **One figma-console-mcp per client** (the default stdio setup). Nothing extra to install or keep running, and each client's copy keeps its own active Figma file. Each copy costs a Node process and a WebSocket port, and ten copies fill the port range (see [The problem](#the-problem-one-figma-console-mcp-per-client-ten-ports)). It is the better choice when you run only a few clients at a time, or when sessions must work in different Figma files at once.
- **figma-console-mcp's hosted modes** (Remote SSE and Cloud Mode, described in [its README](https://github.com/southleft/figma-console-mcp)). One URL on a server Southleft hosts serves every client with no local Node.js process, but with fewer tools than the local server: Remote SSE is read-only, and Cloud Mode adds write tools once you pair the Desktop Bridge plugin and give the hosted server your Figma token (its README lists 96 tools for Cloud Mode against 121 locally). They are the better choice for web AI clients that cannot run Node.js.
- **General-purpose stdio-to-HTTP MCP proxies.** They can also put figma-console-mcp behind one HTTP endpoint, and many serve several stdio servers at once. Depending on the proxy, each HTTP session gets its own child process or shares one; check which before relying on one for the port problem. figma-console-shared does one job: it keeps one figma-console-mcp child for every session, routes progress notifications back to the session that asked, listens on `127.0.0.1` only with a `Host` check, refuses a token file that group or others can access (outside Windows), and ships a launchd service. A general proxy is the better choice when you want to share several MCP servers through one tool, or need authentication or remote access.

## FAQ

### Why do my Figma MCP tools stop working when I run many Claude Code sessions?

Because each session starts its own figma-console-mcp, and all those copies share ten Desktop Bridge ports (9223–9232). When an eleventh copy starts, figma-console-mcp 1.40.9 terminates the oldest copy that has run for at least two minutes, and that session's Figma tools stop working (if none has run that long, the new copy runs without the Desktop Bridge instead). figma-console-shared runs one copy for every session, so only one port is used. See [The problem](#the-problem-one-figma-console-mcp-per-client-ten-ports).

### How do I use figma-console-mcp from several Claude Code sessions at once?

Run it once as a shared service and connect every session to it over HTTP: [install](#install) figma-console-shared, remove the stdio `figma-console` entries first (for example `claude mcp remove figma-console -s user`) so sessions stop starting their own copies, then add it once with `claude mcp add --transport http figma-console http://127.0.0.1:9240/mcp -s user`. Stdio copies left running beside it compete for the same ports, and the shared copy, usually the oldest, is the first one evicted. Details are in [Connect your MCP clients](#connect-your-mcp-clients).

### Is it safe to expose the port to my network?

No. The bridge has no authentication: anyone who reaches the port can use your Figma session and, through it, your Figma token. It binds `127.0.0.1` only, with no setting to change that, and on `/mcp` accepts only `127.0.0.1:<port>` and `localhost:<port>` as the `Host` header, which guards MCP requests against DNS-rebinding attacks from web pages. The `/health` endpoint is not checked; it shows only figma-console-mcp's name and version and the number of open sessions. Do not forward the port with SSH, a reverse proxy or a tunnel. Even on localhost, any process of any user on the machine can reach it; see [Limitations](#limitations).

### Can two sessions work in different Figma files at the same time?

Not safely. All sessions share one figma-console-mcp process, so they share its active file, selection and console log buffer: a session that switches or locks the active file changes it for the others. Only tools given an explicit file key or file URL are unaffected. For parallel work in different files, give those sessions their own stdio copies of figma-console-mcp.

### Does it work with Cursor, Codex or other MCP clients?

It should, if the client supports the Streamable HTTP transport: point it at `http://127.0.0.1:9240/mcp`. Each client gets its own MCP session on the one shared server. Only Claude Code has been tested, and this README gives the command for it only; see your client's documentation for adding an HTTP MCP server.

### Does it work on Linux or Windows?

The bridge is built to; the installer is not. `bridge.mjs` uses only Node.js and the pinned packages, so run `npm ci`, then `node bridge.mjs` under systemd, a scheduled task, pm2 or similar, with the environment variables from [Install](#install). `install.sh` and `uninstall.sh` use launchd and run on macOS only. On Windows the bridge skips the token file's permission check. Neither Linux nor Windows has been tested yet.

### Do I need a Figma access token?

No. Without one, the Desktop Bridge tools work and the tools that call Figma's REST API do not. To add one, put it in a file only you can read; the bridge refuses a token file that group or others can access. See [Install](#install).

### What happens when figma-console-mcp crashes?

The bridge exits with it, and launchd starts the bridge again, which starts a new figma-console-mcp (`KeepAlive`, at most once every 10 seconds). Open sessions are lost: a client that does not start a new session by itself must reconnect (in Claude Code: `/mcp`, then reconnect). Without the launchd service, your own supervisor has to restart `node bridge.mjs`.

## Contributing and security

Bug reports and pull requests are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). Report a vulnerability privately as [SECURITY.md](SECURITY.md) describes, never in a public issue. Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## Credits

All Figma functionality comes from [figma-console-mcp](https://github.com/southleft/figma-console-mcp) by Southleft and the Figma Console MCP contributors, licensed under MIT. This project only adds the sharing layer and is installed alongside it as an npm dependency; it does not modify or redistribute its code.

Built on the [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk).

## License

[MIT](LICENSE) © 2026 Mikhail Nezhinsky
