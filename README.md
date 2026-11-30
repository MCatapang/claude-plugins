# claude-plugins

Personal Claude Code plugin marketplace.

## Plugins

| Plugin | What it does |
|---|---|
| [`gws-tasks`](plugins/gws-tasks) | List, add and complete Google Tasks through the [Google Workspace CLI](https://github.com/googleworkspace/cli) (`gws`) |

## Use it

Add the marketplace, then install a plugin:

```
/plugin marketplace add <path-or-owner/repo>
/plugin install gws-tasks@michaels-plugins
```

During development you can load a plugin straight from its folder instead:

```bash
claude --plugin-dir ./plugins/gws-tasks
```

## `gws-tasks` setup

1. Install the CLI: `npm install -g @googleworkspace/cli`
2. Create a Google Cloud project, enable the **Google Tasks API**, create a **Desktop app** OAuth client, and add your account as a **test user** on the consent screen.
3. Save the client JSON to `~/.config/gws/client_secret.json`.
4. Log in with only the Tasks scope: `gws auth login --scopes https://www.googleapis.com/auth/tasks`, and tick the Tasks permission on the consent screen.
5. Check: `gws auth status` then `gws tasks tasklists list`.

## Safety

- This repo holds no credentials. OAuth tokens stay in `~/.config/gws/` and the OS keyring. Never commit `client_secret.json` or `credentials*.json`.
- Skills that change data (`add-task`, `complete-task`) preview with `--dry-run` and ask for confirmation first.
- `gws` is pre-1.0 and not officially supported by Google, so commands may change between releases.
