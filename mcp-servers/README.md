# MCP Servers

The catalog of MCP (Model Context Protocol) servers the agents use. Nothing in
this directory runs a server, with one exception noted below: every server is
registered with Claude Code at user scope (`claude mcp add --scope user …`) and
started by Claude Code itself.

MCP is reserved for signed-in services. Anything that just runs a program is a
CLI called through Bash (`aa image`, `ffmpeg`, `gh`, `contactbook`).

## Servers in use

| Name in Claude Code | Started with | Auth |
|---|---|---|
| `gmail` (board account) | `npx -y @gongrzhe/server-gmail-autoauth-mcp` | OAuth; `GMAIL_OAUTH_PATH`, `GMAIL_CREDENTIALS_PATH` |
| `gmail-personal` | `npx -y @gongrzhe/server-gmail-autoauth-mcp` | OAuth; same two variables, different paths |
| `google-docs-mcp` | `npx -y @brdemorin/google-docs-mcp-server` | `client_id`, `client_secret`, `refresh_token` |
| `google-drive` | `npx -y @isaacphi/mcp-gdrive` | `CLIENT_ID`, `CLIENT_SECRET`, `GDRIVE_CREDS_DIR` |
| `chrome` | `npx -y chrome-devtools-mcp@latest` | none |
| `apple-mcp` | `npx -y mcp-server-apple-events@1.5.0` (pinned) | macOS permissions |
| `apple-contacts` | `python3 mcp-servers/wrappers/contactbook-mcp-shim.py` | macOS permissions |
| `voicemode` | `uvx voice-mode` | none |

Check what is registered and healthy with `claude mcp list`.

## What lives here

```
mcp-servers/
├── registry/servers.json   # catalog: every server, its status, why it was kept or removed
├── assignments.json        # which agents/teams may use which servers (empty = everyone)
└── wrappers/
    └── contactbook-mcp-shim.py   # the one executable: see below
```

`wrappers/contactbook-mcp-shim.py` sits between Claude Code and the
`contactbook` binary. The binary's tool schemas omit `type: object`, which
Claude Code rejects; the shim adds it and passes everything else through.

## Credentials

Never commit credentials. OAuth client files and tokens live outside the repo,
at the paths each server's environment variables point to. `.env` files are
ignored here.

## History

Until 2026-10-06 this directory also held a Docker layer: one image per server,
a compose file, wrapper scripts that ran `docker run -i`, and build, OAuth and
verify scripts. Nothing had used it since the servers moved to `npx`, so it was
removed. It is in git history if a containerized setup is ever wanted again.
