# Social MCP

[English](README.md) · [Русский](README.ru.md)

Connect your Threads account to an MCP assistant: read posts and conversations,
inspect available insights, publish content, and moderate replies through the
Threads API. Runs locally over stdio. Instagram, X, and Telegram are planned,
not implemented.

**Runs on your computer. Stores your tokens locally. No Social MCP cloud.**

## Privacy and data flow

- Accounts and tokens stay on your computer. There is no Social MCP cloud backend
  or built-in telemetry.
- Threads requests go directly to Meta. Tokens authorize those requests and are
  not passed to the model.
- Tool results go to your MCP client. If you use a cloud AI model, the client may
  send that data to its provider.
- Update checks contact GitHub without account data or tokens.

## Quick start

You can [ask an agent to install it](docs/installation-for-agents.md) or configure
your client manually using the examples below.

You need [uv](https://docs.astral.sh/uv/getting-started/installation/) and Git.
The `uvx` command included with uv prepares Python and project dependencies.
The commands below install release `v0.1.2`.

The server's launch command is:

```bash
uvx --python 3.15.2 --from "git+https://github.com/ituzov/social-mcp.git@v0.1.2" social-mcp
```

Register it with your MCP client, which starts the server when connecting.
The first launch takes time to install dependencies. If the client cannot find
`uvx`, use its absolute path.

**Claude Code** ([MCP documentation](https://code.claude.com/docs/en/mcp)):

```bash
claude mcp add --transport stdio social-mcp -- uvx --python 3.15.2 --from "git+https://github.com/ituzov/social-mcp.git@v0.1.2" social-mcp
```

**Codex** ([MCP documentation](https://learn.chatgpt.com/docs/extend/mcp)):

```bash
codex mcp add social-mcp -- uvx --python 3.15.2 --from "git+https://github.com/ituzov/social-mcp.git@v0.1.2" social-mcp
```

After registration, add this setting to the existing `[mcp_servers.social-mcp]`
table in Codex's `config.toml`, then reload its MCP connection:

```toml
[mcp_servers.social-mcp]
# Keep the existing command, args, and environment settings.
tool_timeout_sec = 300
```

Add the setting to the existing table without duplicating it. This allows time
for media processing: [Codex timeout settings](https://learn.chatgpt.com/docs/extend/mcp#other-configuration-options).

For clients accepting an `mcpServers` JSON configuration:

```json
{
  "mcpServers": {
    "social-mcp": {
      "command": "uvx",
      "args": ["--python", "3.15.2", "--from", "git+https://github.com/ituzov/social-mcp.git@v0.1.2", "social-mcp"]
    }
  }
}
```

Reload the client's MCP connection if needed. Ask your assistant:

> Connect my Threads account.

The assistant gives you a local form URL. Open it on the computer running MCP
and paste your token there. After submitting, ask the assistant to verify the connection.

An alternative for a real terminal is hidden token input:

```bash
uvx --python 3.15.2 --from "git+https://github.com/ituzov/social-mcp.git@v0.1.2" social-mcp connect threads
```

No `.env` file is required for the default setup. Keep tokens out of chat and MCP
configuration files.

## Updating and removing

Ask your assistant: **“Update Social MCP and keep my connected accounts.”**
To update manually, replace the release tag in the client's configuration and
reconnect MCP. The database updates automatically. Update clients sharing one
database together.

Social MCP can notify the assistant about new releases, but never updates itself.
To disable release checks, set `SOCIAL_MCP_CHECK_UPDATES=false`.

To remove the MCP registration:

```bash
claude mcp remove social-mcp
# Or, for Codex:
codex mcp remove social-mcp
```

For JSON-based clients, remove the `social-mcp` entry and close the connection.
Saved accounts remain on your computer; delete the database separately to remove them.

## Get a Threads token

1. Open [Meta for Developers](https://developers.facebook.com/apps/) and create
   an app with the **Access the Threads API** use case.
2. Add your account as a **Threads Tester** under **App roles → Roles**, then
   accept the invitation in [Threads settings](https://www.threads.com/settings/account).
3. Open the app's Threads API settings and generate a user access token.
4. Paste it into the local connection page. Reconnecting the same account updates
   its stored token.

Use Meta's [Threads documentation](https://developers.facebook.com/docs/threads/)
for the current dashboard steps and permission requirements. The setup uses a
manually generated token; there is no OAuth callback, certificate, or tunnel to set up.

Tools need the matching permissions **on the token**, not only enabled in the app:

| Capability | Permissions used by these tools |
| --- | --- |
| Profile and own posts | `threads_basic` |
| Post and account insights | `threads_manage_insights` |
| Publishing, quotes, reposts | `threads_content_publish` |
| Reading replies and conversations | `threads_read_replies` |
| Replying | `threads_content_publish`, `threads_manage_replies` |
| Moderation | `threads_manage_replies` |
| Deleting own posts | `threads_delete` |

API access also depends on Meta's rules and access to the selected content. A
permission shown in the dashboard does not prove a request will succeed.

## Features

- Profile and own posts.
- Account and individual post insights.
- Reading conversations and moderating replies.
- Publishing text, long text, images, and carousels.
- Replies, quotes, reposts, and deleting own posts.
- Continuing interrupted publication preparation.

Recommendation feeds, public post search, and video publishing are not supported yet.

Try asking:

- “Show my latest 10 Threads posts.”
- “Show my account insights for the last week.”
- “Read the conversation under this post.”

Publishing and other changes happen at your request. Your MCP client controls
permission to run tools.

## Storage

Accounts, tokens, and unfinished publication state are stored in local SQLite,
in the OS user data directory for `social-mcp`. An unfinished carousel may also
retain its caption. The database is not encrypted.

To choose another database path, set `SOCIAL_MCP_DB_PATH` in the MCP client's
configuration; see [.env.example](.env.example). If a token expires, reconnect
the account with a new token.

## Development

See [AGENTS.md](AGENTS.md) for contribution and architecture rules.

For development, clone the repository and run from its root:

```bash
uv sync --locked
uv run ruff check .
uv run ruff format --check .
uv run lint-imports
uv run pytest
uv run pytest --import-mode=importlib
uv build
```

[GitHub Actions](.github/workflows/ci.yml) runs checks on pushes and pull requests.
Tests do not publish posts or call the real Meta API.
Connection page translations live in [JSON catalogs](src/social_mcp/threads/connection/locales/).

## License

[MIT](LICENSE). Copyright (c) 2026 Social MCP contributors.
