# Security policy

figma-console-shared is a local HTTP service that holds your Figma session and, if you give it
one, your Figma personal access token. Its security rests on a few boundaries: it listens on
`127.0.0.1` only, on `/mcp` it accepts only `127.0.0.1:<port>` and `localhost:<port>` as the `Host`
header,
it reads the token from a file only you can read and passes it to figma-console-mcp in the
environment, and `install.sh` writes one launchd plist for your user. It has **no authentication**:
any local process that reaches the port can use it (see the README's
[Limitations](README.md#limitations)).

## Reporting a vulnerability

**Use GitHub's private vulnerability reporting:**
<https://github.com/Nezhinskiy/figma-console-shared/security/advisories/new>

That opens a private advisory only the maintainer can see. Please do **not** open a public issue
for anything listed under "What counts" below. If private reporting is unavailable to you, open a
public issue that says only "I have a security report and cannot use private reporting", without
details, and a private channel will be arranged.

This is a single-maintainer project: expect a first reply within a week. Reporters are credited
in the advisory unless they ask otherwise.

## What counts

In scope:

- **The localhost boundary.** Any way to reach `/mcp` from another machine, or from a web page in
  a browser on the same machine (for example by getting past the `Host` check). The `/health`
  endpoint is not Host-checked and shows only figma-console-mcp's name and version and the
  session count; reading it is out of scope.
- **The token.** Any way the token ends up somewhere other than the token file and
  figma-console-mcp's environment: a log line, a command line, the plist, an HTTP response; or
  any way the bridge reads a token file that group or others can access (outside Windows, where
  that check does not run).
- **Session isolation in the bridge.** A response or progress notification meant for one session
  delivered to another, beyond the notifications the README says are broadcast.
- **The installer and uninstaller.** Any way `install.sh` or `uninstall.sh` writes, deletes or
  changes permissions outside the plist, the `LaunchAgents` and log folders, the token file it
  names and the temporary file of `--dry-run`, or puts a value into the plist that changes what
  launchd runs.

Out of scope:

- Anything a local process can do through the port: the bridge has no authentication by design,
  and the README says so.
- Vulnerabilities in figma-console-mcp itself or in the MCP SDK; report those upstream. A pinned
  version that has a published advisory is in scope here: say which advisory.
- Anything that requires write access to the install folder, your home directory or this
  repository.

## Supported versions

Only the latest commit on `main` is supported; a fix lands there.
