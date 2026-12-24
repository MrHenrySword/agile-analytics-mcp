# Agile Analytics local AI connector

> **From version 6.84.0, the connector sends Baytek a short usage summary.**
> It holds the connector version, which tools were called, how each call
> ended, your organization id and a count. It never holds project or team
> names, work item content or ids, the numbers it works out, your questions
> or answers, who you are, or any token (details in "What leaves your
> computer" below). If your team approved the connector because it connects
> only to Azure DevOps, review this first. To turn it off, an extension admin
> opens Configuration → Privacy and chooses "Opt out" under "Usage
> telemetry". To stay on the last version that sends nothing, start the
> connector with `npx -y @baytekdev/agile-analytics-mcp@6.83.3`.

Ask Claude, or another assistant that supports the Model Context Protocol
(MCP), about your team's Agile Analytics numbers: sprint summary, cycle
time, flow efficiency, work in progress, aging and forecast. The connector
runs on your own computer, reads Azure DevOps with your own access, and
answers with the same numbers the Agile Analytics extension shows, because it
runs the extension's own metric code.

It works during the trial and on every paid plan, for the people who hold a
seat (on Team and Business, the assigned people; on Premium and the Founder
plan (grandfathered), everyone in the organization unless an admin limits
access to assigned users; on a trial and on the other older plans,
everyone). It answers only when the extension is installed in your
organization, the organization is on its trial or has a valid license, and a
workflow mapping is saved for the project. From version 6.85.0, it follows
the views an admin restricted under Configuration → Access Control → User
View Permissions. It sends Baytek only a short usage summary, never work item
data, names or questions.

Full guide: https://ado-analytics.baytekdev.com/docs/local-ai-connector/

## Common questions

**How do I connect Claude Desktop to Azure DevOps to get cycle time and flow
efficiency?**
Create a read-only token (step 1), add this connector to Claude Desktop's
config file (step 2), then ask, for example, "Cycle time for team Platform in
project Contoso Web, organization contoso". The `cycle_time` and
`flow_efficiency` tools answer for the last 3, 6 or 12 finished sprints.

**Can GitHub Copilot in VS Code answer questions about my team's work in
progress?**
Yes. Add the connector to your VS Code user `mcp.json` (step 2) and ask in
Copilot Chat's agent mode. The `wip` tool gives the running sprint's items in
progress, and `aging` gives the days each open item has spent in its stage.

**Is this a local MCP server, and does it send my work item data to a third
party?**
It runs on your own computer and reads Azure DevOps with your own access. It
sends Baytek only a short usage summary, never work item data, names or
questions (see "What leaves your computer"). The answers go to your assistant,
and what your assistant does with them is between you and your assistant's
provider.

**Can an AI agent read sprint summaries without access to work item titles?**
Yes. The connector never reads the title, assigned person, tags, description
or comments of a work item. Answers contain numbers, dates, fixed words, ids
and work item ids only (see "What it reads, and what it never reads").

## About Agile Analytics

Agile Analytics is an extension for Azure DevOps, published by Baytek
Software. It adds sprint, flow and forecasting analytics inside Azure DevOps,
built from your own Azure Boards data: Sprint Summary and commitment
reliability, cycle time and flow efficiency, work in progress and aging,
Monte Carlo forecasts, DORA metrics, and reports for stakeholders.

- Every view runs in your browser with four read-only permissions. Sprint
  contents, work item titles, pull requests, code, comments and attachments
  are not sent to a Baytek server.
- Every Azure DevOps organization gets a 30-day free trial on install, with
  no payment details.

Where to go next:

- Install it: https://marketplace.visualstudio.com/items?itemName=Baytek.agile-analytics
- Documentation: https://ado-analytics.baytekdev.com/docs/
- How the numbers are calculated:
  https://github.com/MrHenrySword/agile-analytics-mcp/blob/main/docs/how-the-numbers-are-calculated.md
- What data leaves your organization:
  https://github.com/MrHenrySword/agile-analytics-mcp/blob/main/docs/data-and-privacy.md
- Pricing: https://ado-analytics.baytekdev.com/pricing/
- Release notes: https://ado-analytics.baytekdev.com/release-notes/

## Before you start

- **Node.js 22 or later** on your computer (`node --version`). The connector
  runs with `npx`, which comes with Node.js.
- **Agile Analytics installed** in your Azure DevOps organization, with a
  **workflow mapping saved** for the project you ask about (Configuration →
  Workflow Mapping in the extension).
- **The admin switch on** (it is on unless an admin turned it off; see
  "Turning it off for your organization" below).

## 1. Create a personal access token

In Azure DevOps, open **User settings → Personal access tokens → New Token**.
Pick your organization, an expiry date, and exactly these three scopes:

- **Work Items: Read**
- **Project and Team: Read**
- **Extension Data: Read**

Nothing else is needed. The token only lets the connector read; it cannot
change anything.

### Where the token goes

- **Claude Desktop, on every system:** it does not pass your environment
  variables to connectors, so put the token in the server entry's **`"env"`
  block** as `AZURE_DEVOPS_PAT` (shown in the example below), and keep that
  config file readable by your user account only.
- **Windows, other assistants (Claude Code, VS Code):** set it as a **user
  environment variable named `AZURE_DEVOPS_PAT`** (Start → "Edit environment
  variables for your account" → New), which keeps it out of config files.
  Restart your assistant afterwards so it sees the new variable.
- **macOS and Linux:** desktop assistants do not read your shell profile, so
  put the token in the server entry's **`"env"` block** as
  `AZURE_DEVOPS_PAT` (shown in the examples below), and keep that config file
  readable by your user account only (`chmod 600 <file>`).

If the connector answers `azure-cli-sign-in-required` (`settings-unreadable`
before 6.76.1) although the variable is set, your assistant is not passing it
to the connector: use the `"env"` block.

The token stays in the connector's memory. It is never printed, logged or
written anywhere. It is never sent to Baytek.

## 2. Add the connector to your assistant

The connector starts with:

```
npx -y @baytekdev/agile-analytics-mcp
```

**Claude Desktop** (Settings → Desktop app → Extensions → Edit config, under
Local MCP servers; in older versions Settings → Developer → Edit Config. It
opens `claude_desktop_config.json`: add the `mcpServers` section, keeping
anything already in the file, save, then quit Claude Desktop completely, from
the tray icon too, and open it again):

```json
{
  "mcpServers": {
    "agile-analytics": {
      "command": "npx",
      "args": ["-y", "@baytekdev/agile-analytics-mcp"],
      "env": { "AZURE_DEVOPS_PAT": "<your token>" }
    }
  }
}
```

Claude Desktop needs the token in the entry on Windows too: it does not pass
your environment variables to the connector. Leave the `"env"` line out only
if you sign in with the Azure CLI.

**Claude Code** (one command, stored for your user account only):

```
claude mcp add --scope user agile-analytics -- npx -y @baytekdev/agile-analytics-mcp
```

On macOS and Linux, pass the token into the entry with `-e`:

```
claude mcp add --scope user agile-analytics -e AZURE_DEVOPS_PAT=<your token> -- npx -y @baytekdev/agile-analytics-mcp
```

On Windows, Claude Code starts `npx` through `cmd /c`:

```
claude mcp add --scope user agile-analytics -- cmd /c npx -y @baytekdev/agile-analytics-mcp
```

**VS Code** (Command Palette → "MCP: Open User Configuration", which opens
your user `mcp.json`):

```json
{
  "servers": {
    "agile-analytics": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@baytekdev/agile-analytics-mcp"]
    }
  }
}
```

On macOS and Linux, add `"env": { "AZURE_DEVOPS_PAT": "<your token>" }` to
that entry. Do not put the token in a workspace `.vscode/mcp.json` or a
project `.mcp.json`: those files are often shared or committed.

## 3. Ask

Name the organization (the `dev.azure.com/<org>` part), the project and the
team. For example: "Sprint summary for team Platform in project Contoso Web,
organization contoso". Each answer is the tool's numbers; your assistant
turns them into words.

**First time?** Ask "check the Agile Analytics connector status for
organization contoso" (the `status` tool, below): it says what is still
missing, one check at a time.

### Remembering your organization, project and team

If you mostly ask about one team, set these once in the server entry's
`"env"` block (next to the token) and leave them out of your questions:

```json
"env": {
  "AZURE_DEVOPS_PAT": "<your token>",
  "AGILE_ANALYTICS_ORG": "contoso",
  "AGILE_ANALYTICS_PROJECT": "Contoso Web",
  "AGILE_ANALYTICS_TEAM": "Platform"
}
```

Each one is optional, and a name you do give in a question still wins. The
connector reads them when it starts, so restart your assistant after a
change. A value that is not a valid name answers `invalid-input`. Leaving
them unset (or empty) changes nothing.

## Signing in with the Azure CLI instead

If you would rather not create a token, the connector can use the Azure CLI:
run `az login` once, and leave `AZURE_DEVOPS_PAT` unset. This works for
organizations connected to Microsoft Entra, with an account that is a member
of the organization; Microsoft-account-only organizations cannot use it and
need a token. To pick the Entra tenant, add
`"--tenant", "<tenant-guid>"` to `args` (anything but a GUID is refused).

The connector looks for credentials in this order: `AZURE_DEVOPS_PAT`, then
the older `AZURE_DEVOPS_MCP_TEST_PAT` (still honored, will be removed
later), then the Azure CLI.

## Tools

- `sprint_summary` (`sprintId`, default the last finished sprint): delivered
  items and points, cycle time, carryover, and commitment (committed at the
  end of day one, completed of committed, reliability, scope added and
  removed). Commitment is `null` until the end of day one has passed. An item
  counts only in the sprint of its own Iteration, as the Azure DevOps Velocity
  chart counts it: not in a sprint that only holds its child tasks, and in no
  sprint when its Iteration is not one of the team's sprints (for example the
  backlog, a release or another team's sprint). `listedOnlyThroughTasks`
  (`count`, `finished`, `ids`, `truncated`) says how many items the sprint
  lists only through their tasks count in no sprint for that reason, so your
  assistant can explain a 0. `cycle_time`, `flow_efficiency` and `forecast`
  carry the same field for their sprints, each item once.
- `cycle_time` and `flow_efficiency` (`sprints` 3, 6 or 12, default 6): the
  last N **finished** sprints, never the running one. `from` and `to` are
  the dates those sprints cover (the earliest start and the latest end), so
  your assistant can say the period instead of naming sprints by id.
- `wip`: the running sprint's items in progress right now.
- `aging`: open work in the current sprint, carried-over items from the
  previous sprint included, per item its stage, days in that stage and days
  in flow. `weekendBasis` (`business-days` or `calendar-days`) says which
  day basis the ages use: your saved Aging choice in the extension, else the
  same default the Aging view uses.
- `forecast` (`mode` `howMany` with `windowDays`, default 30; or `when`
  with `backlog`): the Monte Carlo view's default forecast.
- `status` (`org`; `project` and `team` optional): what the connector still
  needs, without stopping at the first problem. It runs the same checks
  every tool runs, in the same order, and gives each one a fixed word:
  `signIn` (`ok` / `sign-in-required`), `settings` (`ok` /
  `settings-unreadable`), `adminSwitch` (`on` / `off`), `licence` (`trial` /
  `licensed` / `licence-inactive`), `seat` (`ok` / `no-seat`),
  `workflowMapping` (`saved` / `workflow-not-mapped`, checked only with a
  project and team) and `plan` (`open` / `assigned-seats`). A check after
  one that failed is `not-checked`; a check that could not run says why with
  an error code (for example `team-not-found`). It also gives the
  connector's version and the organization it looked at, and nothing else:
  no names, no e-mail addresses, nothing about the license but those words.

Every answer also carries `scope`: `includesSubTeams` (the extension's
"Include the sub-teams' work" applies to this team and is on) and
`excludedTeamCount` (how many other teams' items this answer leaves out),
so it counts the same items as the extension does.

The connector counts by the extension's rules. Which work item types count
comes from the Item Types saved in the extension; with none saved for the
team or its project, Bug counts only when the team manages bugs with its
requirements in Azure DevOps, as the Azure DevOps Velocity chart does. An
item is finished when its state matches Complete / Done in the Workflow
Mapping. A state the mapping places in another stage counts in that stage
even when its name has a Done word ("Dev Done" placed in Test), unless an
admin switched that off for the mapping, and a Done word must start a word
of the state name ("Done" matches "Dev Done", not "Abandoned").

On Premium (a plan open to the whole organization, trials and the older
plans included), every answer of the six tools also carries
`openInAgileAnalytics`: a link that opens the matching view of the
extension for that team, built only from the organization, project and
team you gave and fixed words, for example
`https://dev.azure.com/contoso/Contoso%20Web/_apps/hub/Baytek.agile-analytics.agile-analytics-hub#view=cycle-time&team=Platform`.
On Team and Business the answers are the same without the link. When the
plan cannot be read, the link is added.

Every tool is marked read-only for your assistant (it changes nothing and
reads Azure DevOps), has a short title, and publishes the shape of its answer
(an output schema). Each answer comes twice in one reply: as JSON text and as
structured content of that shape.

## Ready-made commands (Premium)

Three commands your assistant can offer in its prompt or slash-command
menu: **Sprint review** (`sprint_review`), **Stand-up** (`stand_up`) and
**Forecast** (`forecast`). Each takes an optional organization, project and
team (the remembered ones by default) and gives your assistant a short task:
which tools to call and how to present the answer (numbers and their dates
first, sample sizes, work item ids to open, never invented titles or names,
and a word of caution when a number rests on few sprints). With no
organization known, the task starts by asking you for it.

The commands are part of the **Premium** plan, that is a plan open to the
whole organization (trials and the older plans count too). On Team and
Business the command answers that it is part of Premium; the six questions
and the `status` check still work on every plan for everyone who holds a
seat: ask them in your own words. When the plan cannot be read, the
command is offered anyway.

## What it reads, and what it never reads

- **Azure DevOps requests:** a fixed list of read requests (plus one work
  item query that selects ids only). Anything else is refused before it is
  sent.
- **Work item fields:** state, type, dates, sprint and area path,
  estimates, board column and the blocked flag. **Never** the title,
  assigned person, tags, description or comments.
- **Team settings:** the team's sprints and working days, which teams sit
  under this one and, when no Item Types are saved, whether the team manages
  bugs with its requirements (its backlog configuration).
- **Work item types:** the project's work item type names and, when an
  aging answer has open items in states the Workflow Mapping does not
  cover, each type's states with their Azure DevOps category, so finished
  or removed states are left out as the Aging view does.
- **Agile Analytics settings:** the saved workflow mapping, the "Exclude
  from metrics" list, the Item Types mapping, the admin switch, the
  organization's Usage telemetry choice, your own
  WIP limit and weekend preferences, the organization and project weekend
  defaults, and the sub-teams choice: named settings only. It never lists
  the settings, so it cannot see other values.
- **Your seat:** the plan's access rule the extension last stored and, when
  it limits seats, the organization's access list (who is assigned, who is
  an extension admin, and who asked for access) and your own Azure DevOps
  identity, to see whether you hold a seat. They are used on your computer
  for a yes or no. None of it is put in an answer.
- **Your views:** the organization's access list (which views members may
  see, and who is an extension admin) and, only when the tool's view is
  restricted for members, your own Azure DevOps identity, to follow User View
  Permissions exactly as the extension does. Used on your computer for a yes
  or no; none of it is put in an answer.
- **License state:** whether your organization is on its trial or has a
  valid license, from what the extension last stored in Azure DevOps: the
  plan, when the license was last validated, the trial dates and when the
  extension last reached the license server. **Never** the activation token,
  the license's id or the organization name on it.
- **Your organization's id:** read from Azure DevOps just before a usage
  summary is sent (the same read the seat check makes), so the summary
  names the organization by its id, never by the name you typed.
- **Never** guesses a workflow mapping: no saved mapping means the answer
  `workflow-not-mapped`.

Answers contain numbers, dates, fixed words, ids and work item ids only,
never a title, a name or a comment. The exceptions are what you typed
yourself: the link back to the extension (organization, project and team)
and, in the `status` answer, the organization name and the connector's
version.

## What leaves your computer

`dev.azure.com` and `extmgmt.dev.azure.com`, with your own access, for
everything it reads. One more address, `ado-analytics.baytekdev.com`,
receives the usage summary and nothing else. The license is still checked
on your computer from what is stored in your Azure DevOps organization, not
by asking Baytek. The answers go to your assistant, and what your assistant
does with them is between you and your assistant's provider.

### What the local AI connector sends to Baytek

From version 6.84.0, the connector adds up its calls and sends Baytek a
short usage summary when the assistant ends the session, and after any 15
minutes without a call, so a long session can send more than one. It never
sends a message per question.
Baytek keeps one total a day for each organization. The summary holds five
things:

1. The connector's version.
2. Which tools were called, by their fixed names (for example
   `sprint_summary`).
3. How each call ended: worked, `licence-inactive`, `no-seat`,
   `disabled-by-admin`, or an error category. A call answered
   `view-restricted` is not counted.
4. Your Azure DevOps organization id, the same id the extension already
   sends.
5. A count of calls for each tool and outcome.

We use it to keep the service secure, to spot misuse, and to see whether the
connector works as designed.

### What it never sends

Project or team names. Work item content or work item ids. The numbers it
works out for you. Your questions or your assistant's answers. Who you are:
no name, no email address, no user id. Your personal access token or any
other sign-in token. The five things above are the whole message.

Like any web request, the summary arrives from your computer's IP address.
We use it only to limit abuse and do not keep it with the summary.

### How to turn it off

An extension admin opens Configuration → Privacy and chooses "Opt out"
under "Usage telemetry". From then on the connector sends nothing to
Baytek, for everyone in the organization, and keeps answering as before.
"Allow the local AI connector" in Configuration → General is a different
switch: it turns the connector itself off. The connector follows only the
Usage telemetry choice in Configuration → Privacy. It does not run in a
browser, so it cannot see your browser's Global Privacy Control signal.

### What happens when our server cannot be reached

Nothing changes for you. The connector answers as normal: the same numbers,
no error message. It never waits for our server before it answers.

### What stays exactly as it is

The connector runs on your own computer, only reads, and uses your own Azure
DevOps access. Your work item data is never sent to Baytek. The license and
the seat are still checked on your computer.

## Turning it off for your organization

An organization admin can turn the connector off for everyone in the
extension: **Configuration → General, "Allow the local AI connector"**. It
is on unless turned off. The connector reads this setting before every
answer; when it is off, every tool answers `disabled-by-admin`, and when it
cannot be read the answer is `settings-unreadable`, never "on". The switch
is honored by the connector on each person's computer; it does not change
anyone's Azure DevOps permissions.

## Errors

Errors are a bare code, for example `{"error":"workflow-not-mapped"}`:

- `azure-cli-sign-in-required`: Azure DevOps did not accept your sign-in, or
  there is none. Check that `AZURE_DEVOPS_PAT` is set, has not expired and has
  the three scopes (see step 1). On the Azure CLI route, run `az login` again;
  if the organization is not connected to Microsoft Entra, or your account is
  not a member of it, the Azure CLI route cannot work there, so use a token.
- `workflow-not-mapped`: save a workflow mapping for this project in the
  extension first.
- `disabled-by-admin`: an admin turned the connector off.
- `no-seat`: Agile Analytics is open to assigned people only (always on Team
  and Business, on Premium and the Founder plan (grandfathered) when an admin
  limits access to assigned users),
  and you are not one of them. Ask an extension admin to assign you in
  Configuration → Access Control. On a trial and on the other older plans everyone
  in the organization can use the connector. Two things to check first: open
  Agile Analytics in Azure DevOps once and ask again (after a plan change the
  connector sees the new plan only once the extension has stored it), and
  make sure the token or the Azure CLI sign-in belongs to the same account
  you use in the browser.
- `view-restricted`: your Agile Analytics admin has restricted this tool's
  view for you (Configuration → Access Control → User View Permissions; for
  example Cycle Time for `cycle_time`). The connector follows the same rule
  as the extension, so ask that admin if you need the view.
- `licence-inactive`: the organization's trial has ended and it has no valid
  license, or its license has not been confirmed for 30 days. That happens
  when nobody has opened the Agile Analytics hub page for 30 days (a
  dashboard widget does not count), or when the stored license needs
  attention. Open Agile Analytics in Azure DevOps: a valid license is
  confirmed again when the hub opens, and the trial-ended screen shows how to
  add a license key. If the answer stays the same, an admin opens
  Configuration → License and follows the message there, or writes to
  license@baytekdev.com.
- `settings-unreadable`: the extension's settings could not be read (is the
  extension installed, and does the token have Extension Data: Read?).
- `throttled`: Azure DevOps is limiting how fast your account can read, and
  was still busy after the connector asked again. Wait a minute and ask
  again.
- `timed-out`: Azure DevOps took too long to answer. Ask again, or ask for
  fewer sprints.
- `forbidden`: your Azure DevOps account cannot read this project or team.
  Ask a project admin for access, or check the token's scopes.
- `ado-request-failed`: Azure DevOps refused or failed a request (check the
  token's scopes and expiry).
- `team-not-found`, `sprint-not-found`, `no-finished-sprints`,
  `invalid-input`, `request-not-allowed`, `internal-error`.

## What it keeps between calls

The project's team list, each team's areas, each team's working days and
whether each team manages bugs with its requirements are kept in memory for
10 minutes; nothing is written to disk, and closing the assistant forgets
them. The counts for the usage summary are kept in memory until they are
sent. Everything else, including the admin switch and the workflow mapping,
is read fresh on every call. A team, area or bug-setting change in Azure
DevOps can take up to 10 minutes to show; restart the assistant to see it at
once.

## Not in this version

- **Aging zones and trend** (the p50/p85 bands and the per-sprint trend).

## Help and security

- Questions and problems: https://ado-analytics.baytekdev.com/support/ or
  support@baytekdev.com.
- Security reports, in private:
  https://github.com/MrHenrySword/agile-analytics-mcp/security/advisories/new
  or support@baytekdev.com with the subject line `[SECURITY]`.
