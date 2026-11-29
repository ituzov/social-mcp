# Social MCP installation instructions for agents

[English](installation-for-agents.md) · [Русский](installation-for-agents.ru.md)

[Quick start](../README.md#quick-start)

Follow these steps when the user requests installation of Social MCP.
For repository development, use [AGENTS.md](../AGENTS.md).

1. **Identify the target client.** Use the client and installation scope from the
   user's request or existing configuration. Ask only if they cannot be determined.
   Inspect the existing MCP configuration and preserve unrelated settings.
2. **Verify the release.** Use the release tag in [Quick start](../README.md#quick-start), or the version the
   user requested, from `ituzov/social-mcp`. Check that the tag is published before
   running installation commands. If it is missing, report the unavailable release;
   do not silently switch to `main` or invent a working download URL.
3. **Check prerequisites.** Run `uvx --version` and `git --version`. Install only
   missing prerequisites using the [official uv installation instructions](https://docs.astral.sh/uv/getting-started/installation/)
   and the platform's Git installation method, within the user's authorized scope.
   Use an absolute path to `uvx` if the MCP client cannot resolve it.
4. **Prepare the package.** Use the pinned launch command from [Quick start](../README.md#quick-start) with
   `--help` appended. Let the first dependency installation finish and check for
   a successful exit. This checks the launcher, not the MCP connection.
5. **Register the server.** Use the matching client command or JSON configuration
   from [Quick start](../README.md#quick-start). Register the launch command **without `--help`**, with stdio
   transport. If a `social-mcp` entry already exists, compare it first: leave an
   identical entry unchanged and update only the requested fields if needed.
   Do not add a duplicate or overwrite other servers.
   For Codex, add `tool_timeout_sec = 300` to the existing
   `[mcp_servers.social-mcp]` table to allow time for media processing. For other
   clients, use their own timeout settings.
6. **Verify the MCP connection.** Reconnect MCP and call `threads_list_accounts`.
   An empty list is a successful installation. If this session cannot reload MCP,
   give the exact user reconnect step and report verification as pending.
7. **Guide account setup when requested.** Follow [Guided Threads setup](#guided-threads-setup).
   Check what the user already has before assuming they can paste a token.
   Continue through account verification; do not stop at an unexplained form URL.
8. **Report the result.** State the installed release tag, target client and scope,
   configuration location, and checks actually completed. Distinguish server
   installation from account connection; report any blocked or pending step.

## Guided Threads setup

Use this flow when the user needs to connect an account. Skip completed steps.
Recommend a regular browser for Meta: if an embedded preview shows a login or
page-unavailable error, try the same URL in Chrome or Safari. That error alone
does not mean the app is missing.

1. **Find the starting point.** If the conversation does not already establish it,
   ask: “Do you already have a Threads access token, a Meta developer app, or are
   you starting from scratch?” With a ready token, go directly to the local form.
2. **Developer access.** If needed, link [Meta for Developers](https://developers.facebook.com/)
   and guide the user through Meta's current developer registration screens.
   Let the user complete login, identity checks, and verification privately.
   If Meta blocks registration, explain the actual blocker and pause that step;
   do not promise that registration always succeeds or invent a workaround.
3. **Threads app.** Link the [app dashboard](https://developers.facebook.com/apps/).
   Help the user create an app with the Threads API use case, or use their existing
   Threads app. Guide one step at a time, confirm progress, and adapt to the actual
   screen rather than assuming button names or repeating completed setup.
4. **Tester and token.** Help add the target Threads account as a Threads Tester
   and accept the invitation in [Threads settings](https://www.threads.com/settings/account).
   Then guide the user to the app's user token generator. Request only permissions
   needed for the intended features; see the [permission table](../README.md#get-a-threads-token).
   App ID, App Secret, an OAuth callback, and a tunnel are not required by Social
   MCP's token-import form. If the dashboard differs, consult the current
   [Threads documentation](https://developers.facebook.com/docs/threads/) and ask
   for a description of the screen without secrets.
5. **Import privately.** Call `threads_connect` and show the returned local URL;
   its page also contains setup instructions. Ask the user to paste the token
   only there, on the machine running MCP. Never request tokens, passwords,
   verification codes, or App Secret in chat or put them in MCP configuration.
6. **Confirm the result.** Once the form is submitted, check the connection with
   `threads_connect` and read the profile through `threads_get_profile`. Report
   the verified username. Do not claim success before confirmation or publish
   a test post.

## Updating an existing installation

Update when the user requests it. A version notice alone does not authorize changes.

1. Check the installed version and the requested published release.
2. Preserve the database path, connected accounts, and unrelated client settings.
   If other clients share this database, coordinate their upgrade too.
3. Replace the pinned release tag and reconnect MCP. Database migration is automatic;
   do not run Alembic manually, reset the database, or require account reconnection.
4. Verify the installed version and available tools. Report any pending checks.
