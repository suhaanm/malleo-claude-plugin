# Malleo for Claude Code

[Malleo](https://getmalleo.com) lets the people who use your app change it by asking. This plugin connects Claude
Code to your Malleo Cloud workspace, so you can set Malleo up in your codebase, read what your dashboard says, turn
what your users asked for into work, and change who can ask, all without leaving your editor.

## What you can ask

| Skill | What it does |
|---|---|
| setup | Adds Malleo to the app in this repository: works out the stack, picks or creates the project, has Malleo run its server with your app's addresses and sign-in, adds Malleo's tag to your pages, connects the databases, code and services you choose (your tracker, your own AI provider keys, people data, webhooks), and checks that the widget loads. |
| insights | Reads your dashboard for a period and reports what matters: the numbers, unusual days, what people asked for, what happened to their changes, who comes back, changes that broke, usage against your plan and what waits for your team, with next steps. |
| requests | Groups what your users asked Malleo for and couldn't get, ranks it by how many people asked, and files the ones you choose in Linear, Jira or GitHub Issues, or builds one here. |
| who-can-ask | Changes who may ask Malleo and how often, shows how many people would gain or lose access, and saves only when you agree. |

You don't have to use the skills by name. Ask in your own words ("how did Malleo do this month?", "limit free users to
five changes a day") and Claude picks the right one. Claude can also use any of Malleo's tools directly.

## Safe by design

- The first time Claude uses a Malleo tool, you sign in to Malleo and choose the workspace it works in.
- Claude acts as you, with your role in the workspace. It can't do anything your role can't.
- At sign-in you choose what it may do: see insights and settings (always), set things up, create API keys and
  webhooks, and connect data and services (the last two off unless you tick them). A new key or secret is shown once
  and never goes into the chat or into a file that gets committed. A database's login, a code host's or tracker's
  token, an AI provider key or a people data service's key goes only to Malleo, kept encrypted, and only an admin can
  connect a database or people data.
- Anything risky (pausing or archiving a project, taking access away, revoking a key, a webhook's new secret,
  disconnecting a database, code host, tracker, AI provider key or people data) shows you a preview first and happens
  only after you say yes.
- Every change is in your workspace's audit log, marked as made through Claude.
- Billing, your team and roles stay in the dashboard.
- End the connection at any time in the Malleo dashboard, under Settings or Your account.

## What's inside

One connection to Malleo Cloud's MCP server, signed in with OAuth, and the four skills above, written in plain
Markdown. Nothing else: the plugin talks only to Malleo Cloud.

## AI models behind some answers

Most tools answer straight from your Malleo workspace, with no AI model involved. A few hand part of the work to
another AI model, and say so in their descriptions:

- **AI summary** (`get_ai_summary`): the written summary of a period is written by a Malleo model, an AI model that
  Malleo Cloud runs, from your workspace's figures. The text you read is that model's.
- **Your own AI keys** (`add_ai_key`, `check_ai_key`, `test_ai_model`): adding, checking or testing a key your
  workspace chose sends a short test message to that key's AI provider (such as OpenAI), and Malleo reports whether
  its model answered.

The changes your app's users ask Malleo for are written by Malleo models, or by your workspace's own AI provider if
you chose one. This plugin only reads and reports on them.

## Data it sends

Each tool call goes to Malleo's MCP server, signed in as you, with what Claude passes to that tool: a project, a
period, a rule you asked for, a note, and, only when you ask for them to be connected, a database's address, a
code host's or tracker's token, an AI provider key or a people data service's key. The answers come from your Malleo workspace: figures, settings and what your
app's users asked for. Your users' names and emails stay hidden unless a workspace admin turns them on. Nothing else
leaves your machine through this plugin. Malleo's [privacy policy](https://getmalleo.com/legal/privacy) covers what
Malleo keeps.

## Help

Docs: [getmalleo.com/docs](https://getmalleo.com/docs#mcp). Questions: support@getmalleo.com.

Malleo's MCP server works on every Malleo Cloud plan, Free included. Tools a plan doesn't include say which plan
unlocks them.

## License

MIT
