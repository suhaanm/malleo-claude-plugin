# Malleo for Claude Code

[Malleo](https://getmalleo.com) lets the people who use your app change it by asking. This plugin connects Claude
Code to your Malleo Cloud workspace, so you can set Malleo up in your codebase, read what your dashboard says, turn
what your users asked for into work, and change who can ask, all without leaving your editor.

## Install

In your terminal:

```sh
claude plugin install malleo --marketplace suhaanm/malleo-claude-plugin
```

Or inside Claude Code:

```text
/plugin marketplace add suhaanm/malleo-claude-plugin
/plugin install malleo@malleo
```

Then sign in once: run `/mcp`, choose `malleo` and sign in to getmalleo.com in the browser that opens. Pick the
workspace and what Claude may do there. You can change or end this at any time in the dashboard.

## What you can ask

| Skill | What it does |
|---|---|
| `/malleo:setup` | Adds Malleo to the app in this repository: works out the stack, picks or creates the project, follows the setup guide, puts a test key in your local env file and checks that the server checks in. |
| `/malleo:insights` | Reads your dashboard for a period and reports what matters: the numbers, unusual days, what people asked for, changes that broke and usage against your plan, with next steps. |
| `/malleo:requests` | Groups what your users asked Malleo for and couldn't get, ranks it by how many people asked, and files the ones you choose in Linear, Jira or GitHub Issues, or builds one here. |
| `/malleo:who-can-ask` | Changes who may ask Malleo and how often, shows how many people would gain or lose access, and saves only when you agree. |

You don't have to use the skills by name. Ask in your own words ("how did Malleo do this month?", "limit free users to
five changes a day") and Claude picks the right one. Claude can also use any of Malleo's tools directly.

## Safe by design

- Claude acts as you, with your role in the workspace. It can't do anything your role can't.
- At sign-in you choose what it may do: see insights and settings (always), set things up, and create API keys (off
  unless you tick it). A new key is shown once and goes into a git-ignored env file, never into the chat or a commit.
- Anything risky (pausing or archiving a project, taking access away, revoking a key) shows you a preview first and
  happens only after you say yes.
- Every change is in your workspace's audit log, marked as made by an agent.
- Billing, your team, roles, AI provider keys and webhooks stay in the dashboard.
- End connections in the dashboard under Settings, AI agents, or for your own account under Your account.

## What's inside

- `.mcp.json`: one remote MCP server, `https://getmalleo.com/mcp`, signed in with OAuth.
- `skills/`: the four skills above, as plain Markdown.

There are no hooks, scripts or binaries. The plugin talks only to getmalleo.com.

## Data it sends

Each tool call goes to Malleo's MCP server at getmalleo.com, signed in as you, with what Claude passes to that tool:
a project, a period, a rule you asked for, a note. The answers come from your Malleo workspace: figures, settings and
what your app's users asked for. Your users' names and emails stay hidden from agents unless an admin turns them on.
Nothing else leaves your machine through this plugin. Malleo's [privacy policy](https://getmalleo.com/legal/privacy)
covers what Malleo keeps.

## Without the plugin

To add only the MCP server:

```sh
claude mcp add --transport http malleo https://getmalleo.com/mcp
```

To share it with your team, commit this `.mcp.json` at the root of your repository:

```json
{
  "mcpServers": {
    "malleo": { "type": "http", "url": "https://getmalleo.com/mcp" }
  }
}
```

Or have Claude Code offer the whole plugin to everyone who opens the repository, in `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "malleo": { "source": { "source": "github", "repo": "suhaanm/malleo-claude-plugin" } }
  },
  "enabledPlugins": { "malleo@malleo": true }
}
```

## Help

Docs: [getmalleo.com/docs#mcp](https://getmalleo.com/docs#mcp). Questions: support@getmalleo.com.

Malleo's MCP server works on every Malleo Cloud plan, Free included. Tools a plan doesn't include say which plan
unlocks them.

## License

MIT
