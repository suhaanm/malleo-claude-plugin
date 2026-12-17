# Malleo for Claude Code

[Malleo](https://getmalleo.com) lets the people who use your app change it by asking. This plugin connects Claude
Code to your Malleo Cloud workspace, so you can set Malleo up in your codebase, read what your dashboard says, turn
what your users asked for into work, and change who can ask, all without leaving your editor.

## Getting started

Add Malleo from the Claude plugin directory. The first time Claude uses a Malleo tool, sign in to Malleo from Claude
Code's MCP menu: choose the workspace and what Claude may do there. You can change or end this at any time in the
Malleo dashboard.

## What you can ask

| Skill | What it does |
|---|---|
| setup | Adds Malleo to the app in this repository: works out the stack, picks or creates the project, follows the setup guide, stores a test key safely and checks that the server checks in. |
| insights | Reads your dashboard for a period and reports what matters: the numbers, unusual days, what people asked for, changes that broke and usage against your plan, with next steps. |
| requests | Groups what your users asked Malleo for and couldn't get, ranks it by how many people asked, and files the ones you choose in Linear, Jira or GitHub Issues, or builds one here. |
| who-can-ask | Changes who may ask Malleo and how often, shows how many people would gain or lose access, and saves only when you agree. |

You don't have to use the skills by name. Ask in your own words ("how did Malleo do this month?", "limit free users to
five changes a day") and Claude picks the right one. Claude can also use any of Malleo's tools directly.

## Safe by design

- Claude acts as you, with your role in the workspace. It can't do anything your role can't.
- At sign-in you choose what it may do: see insights and settings (always), set things up, and create API keys (off
  unless you tick it). A new key is shown once and never goes into the chat or into a file that gets committed.
- Anything risky (pausing or archiving a project, taking access away, revoking a key) shows you a preview first and
  happens only after you say yes.
- Every change is in your workspace's audit log, marked as made through Claude.
- Billing, your team, roles and AI provider keys stay in the dashboard.
- End the connection at any time in the Malleo dashboard, under Settings or Your account.

## What's inside

One connection to Malleo Cloud's MCP server, signed in with OAuth, and the four skills above, written in plain
Markdown. Nothing else: the plugin talks only to Malleo Cloud.

## Data it sends

Each tool call goes to Malleo's MCP server, signed in as you, with what Claude passes to that tool: a project, a
period, a rule you asked for, a note. The answers come from your Malleo workspace: figures, settings and what your
app's users asked for. Your users' names and emails stay hidden unless a workspace admin turns them on. Nothing else
leaves your machine through this plugin. Malleo's [privacy policy](https://getmalleo.com/legal/privacy) covers what
Malleo keeps.

## Help

Docs: [getmalleo.com/docs](https://getmalleo.com/docs#mcp). Questions: support@getmalleo.com.

Malleo's MCP server works on every Malleo Cloud plan, Free included. Tools a plan doesn't include say which plan
unlocks them.

## License

MIT
