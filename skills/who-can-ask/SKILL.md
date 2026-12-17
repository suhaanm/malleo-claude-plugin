---
name: who-can-ask
description: Change who can ask Malleo in an app and how often. Reads the project's access rules, limits and tiers, drafts the change the user describes, shows how many people would gain or lose access before saving, and saves it only once the user agrees. Use when the user asks to limit, open up, roll out or restrict Malleo, or to set per-plan limits.
argument-hint: "[project] [what to change]"
---

# Who can ask, and how often

Each Malleo project has rules for who may ask Malleo for changes (everyone signed in, or only people who match
conditions on their sign-in claims) and limits on how many changes a person may make, with tiers for different
groups. This skill changes them safely.

What the user asked for, if anything: $ARGUMENTS

## 1. Read what's saved

Call `get_workspace`, then `get_access_rules` for the project. Keep the `stamp`: it proves you are editing what is
saved now. The answer also has:

- `access` and `limits`, the saved rules;
- `claims`: the claim names and values the app's sign-in really sends (such as `plan`, `role`, `org.id`), with how
  many people have each. Write conditions with these names and values, not guesses;
- `format`: how conditions, groups and tiers are written;
- `planAllowsRules`: false means the workspace's plan doesn't include rules; say so and give the Billing link from
  `get_dashboard_link` instead of drafting.

## 2. Draft

Change only what the user asked for. Start from the saved `access` and `limits` and edit them; the tool takes the
whole objects, so keep everything else as it is.

- Write rules exactly as `format` says: it lists every operator and the value each takes. Values are text, numbers
  and dates included (`"5"`, `"2026-12-31"`), or lists of text.
- Conditions are `{claim, op, value}` inside groups `{join: "all" | "any" | "none", items: [...]}`, for example
  `{"claim": "plan", "op": "in", "value": ["free", "trial"]}`.
- Special claims: `$person` (end user ids), `$rollout` (a share of people, 0 to 100), `$now` (dates), `$weekday` and
  `$time` (days and hours, with a time zone in `tz`).
- Limit tiers are `limits.overrides`, each with a `name`, a `when` and its own limits. The first tier that matches
  applies, so order them from most specific to least.
- If a call answers with a problem in the draft (a path and what was expected), fix that part and try again.

If the request is ambiguous (which plan names, which time zone), ask once before drafting.

## 3. Preview

Call `preview_access_rules` with the draft. Tell the user in one or two lines what saving would do: how many people
would gain access, lose it, or may change (Malleo can't tell for claims it doesn't keep), and whether signed-out
visitors are affected. Show the draft in plain words, not JSON.

## 4. Save with a yes

Once the user agrees, call `update_access_rules` with the project, the `stamp` and the draft.

- If people would lose access, the first call saves nothing and answers `needsConfirmation` with a preview and a
  `confirm` value. Show the preview. Only if the user says yes, call again with the same arguments plus `confirm`.
  The value lasts five minutes.
- If the answer says someone saved since you read the rules, nothing was saved: call `get_access_rules` again, redo
  the edit on what's saved now, and preview again.

Finish with the new rules in plain words and the project's Access page link. Limits apply right away; who-can-ask
rules reach the app's Malleo server within a minute.

## Rules

- Never widen or narrow access beyond what the user asked for.
- The team's roles and who sees what in the dashboard are not access rules: they stay in the dashboard
  (`get_dashboard_link`).
