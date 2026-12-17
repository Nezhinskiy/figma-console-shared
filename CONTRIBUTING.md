# Contributing to figma-console-shared

Thank you for helping. figma-console-shared is small on purpose: one bridge script
([`bridge.mjs`](bridge.mjs)), a launchd installer for macOS and a self-test. All Figma
functionality comes from [figma-console-mcp](https://github.com/southleft/figma-console-mcp);
a problem with a Figma tool itself belongs there.

## Before you start

- **A bug in the bridge or the installer**: open a
  [bug report](https://github.com/Nezhinskiy/figma-console-shared/issues/new?template=bug_report.yml)
  with the log lines and the output of the health check.
- **A change to what the bridge does**: open an issue first. A proposal is cheaper to discuss than
  a pull request.
- **A security problem**: see [SECURITY.md](SECURITY.md). Do not open a public issue.

## Checks

There is no CI yet. Before you open a pull request, run what applies to your change:

```bash
npm ci
node --check bridge.mjs && node --check selftest.mjs
bash -n install.sh && bash -n uninstall.sh
./install.sh --dry-run      # macOS: prints the generated plist, touches nothing
```

and the self-test, which opens two concurrent MCP sessions. Without launchd, run the bridge from
your working copy on a spare port in one terminal and the self-test in another:

```bash
FIGMA_SHARED_PORT=9250 node bridge.mjs
node selftest.mjs 9250
```

`./install.sh` from the working copy, then `npm run selftest`, also works, but it replaces an
installed service: re-run `./install.sh` from your install folder afterwards.

Say in the pull request which of these you ran, on which OS and Node.js version. A change to how
the bridge talks to figma-console-mcp or to the MCP SDK should be tried with figma-console-mcp's
Desktop Bridge plugin connected.

## Upgrading the pinned packages

Versions are pinned in `package.json`. To move to a newer figma-console-mcp or MCP SDK, bump the
version, run `npm install` to update `package-lock.json`, run the checks above, and say in the pull
request which version you tested. Update the version named in the README where it describes
figma-console-mcp's behaviour.

## Coding assistants

You may use coding assistants. Say in the pull request which parts a tool wrote. Read every
changed line and be able to explain it: a pull request whose author cannot answer a reviewer's
question about its own code is closed. Issues and comments must be written, or at least checked,
by you.

## Pull requests

- One change per pull request, with a title that says what it changes and why.
- Keep the README's [Limitations](README.md#limitations) true: a change that lifts or adds a limit
  updates that list.

By contributing you agree that your contribution is licensed under the [MIT License](LICENSE)
and that you will follow the [Code of Conduct](CODE_OF_CONDUCT.md).
