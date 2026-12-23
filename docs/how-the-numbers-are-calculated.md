# How the numbers are calculated

Agile Analytics for Azure DevOps works out every number from your own Azure
Boards data: work items, their state changes and their sprint (iteration)
history. This page gives the rule behind each of the main numbers in plain
words. The website has the full guides; each section links to one.

The local AI connector in this repository runs the extension's own metric
code, so your assistant gets the same numbers by the same rules.

## The one setting everything depends on: Workflow Mapping

Every team names its board states differently. Workflow Mapping says which of
your states mean new, queued, in progress, test, review and done. The
extension reads your board and maps it for you the first time an admin opens
the project, and an admin can change it under Configuration.

Cycle time, flow efficiency, throughput, commitment reliability and carryover
all follow that mapping. If a number looks wrong, check the mapping first.

An open work item in a state the mapping does not cover is still shown:
Aging & Blocked lists it in a "Not mapped" lane, with its own state and its
days in that state. States Azure DevOps files as finished or removed are left
out.

Guide: https://ado-analytics.baytekdev.com/docs/workflow-mapping/

## Which items count

**Work item types.** The types chosen in Configuration → Item Types. With
nothing saved there, Bug counts only for a team that manages bugs with its
requirements in Azure DevOps, as in the Azure DevOps Velocity chart.

**One sprint per item.** For throughput, velocity and forecasts, an item
counts only in the sprint its own Iteration names, as in the Velocity chart:
not in a sprint that only holds its child tasks, and in no sprint when its
Iteration is not one of the team's sprints (for example the backlog, a
release or another team's sprint). Planned Items, Scope Change and Carryover
look at the sprint's history instead, so a planned story that moved on still
counts there.

## Flow

| Number | Rule |
| --- | --- |
| **Cycle time** | From the first move into an In Progress state to the move into a Done state, in calendar days with decimals. An item that was never In Progress starts at its Activated Date, else at its first Test or Review state, else on the day it was created (an estimate). Moves between Done states add no time. A reopened item stops the clock only when it is done again. Shown with p50, p70, p85 and p95 lines. Quote a percentile, not an average. |
| **Lead time** | From the day the item was created to the same finish as cycle time, so it includes time waiting in the backlog. |
| **Throughput** | How many items finished. For a sprint, the sprint's items that are in a state mapped as Done now, also when they were closed after the sprint ended. |
| **Work in progress (WIP)** | Items of the team's current sprint that have started and are not finished. A started item also counts while one of its tasks is in that sprint. Compared with one WIP limit per team. Items in the Removed state do not count. |
| **Work item age** | How long each unfinished item has been in flow so far, shown against the team's own p50 and p85. |
| **Flow efficiency** | Touch time divided by cycle time. Time in states mapped as In Progress, Test or Review counts as active; time in queued or waiting states counts as wait. A state whose name signals a queue (for example "ready for", blocked, waiting, on hold) counts as wait even when it is mapped as active. |

A running sprint is never part of an average, a trend or a forecast by
sprints. Those use finished sprints only. A forecast by weeks uses complete
weeks, also the ones inside a running sprint.

Guide: https://ado-analytics.baytekdev.com/blog/azure-devops-metrics/

## Sprints

**Planned Items (the commitment).** What the sprint holds at the end of its
first day, measured in UTC. A planning meeting held on the first day still
counts. A work item also counts as planned when its own Azure DevOps history
shows it was already in the sprint at the end of day 1, for example a story
planned the day before the sprint starts.

**Scope Change.** Work added after day 1 that is still in the sprint, and
planned work taken out of it while it ran. Unfinished work that is moved on
after the sprint has ended is not removed scope. An item that goes in and comes straight out again
is neutral. A work item that was not in the sprint while it ran and was moved
into it after the sprint's last day is not added scope: Sprint Summary lists
it on its own line. A work item created directly in a past sprint still
counts as added.

**Commitment reliability.** The share of planned items that were done by the
end of the sprint. Work finished up to 24 hours after the last sprint day
still counts as done, so a late close in another time zone is not held
against the team. Planned items that were moved out of the sprint still
count. Items in the Removed state, or in a state you exclude from metrics,
count on neither side.

**Carryover.** An item is carried over when all three are true:

1. It sat in the sprint at the end of at least one sprint day. An item pulled
   in by mistake and taken out again the same day never counts.
2. It was not in a state your Workflow Mapping calls Done 24 hours after the
   last sprint day, or at the moment it left the sprint.
3. It was still in the sprint when the sprint ended, or it was moved straight
   into the next sprint. Moving it anywhere else, such as back to the
   backlog, makes it removed scope instead.

The carryover percentage is carryover items divided by every item that was in
the sprint at the end of at least one day. Items in the Removed state, or in a
state you exclude from metrics, are left out. It can never go over 100%.

Guides: https://ado-analytics.baytekdev.com/docs/carryover/ and
https://ado-analytics.baytekdev.com/blog/how-to-see-scope-change-during-a-sprint-azure-devops/

## Forecasts

Monte Carlo forecasting resamples the throughput of your finished sprints in
10,000 trials: the 6 newest unless you choose others, and up to 12 on the
Sprint Forecast dashboard widget and for several teams. It answers "how many items by this date?" or "when
will this many items be finished?" as a range, at 50%, 70%, 85% and 95%
confidence, not as a single date.

By weeks, it resamples the items finished in each of the last 8, 12 or 26
complete weeks (Monday to Sunday, UTC; the current week is not included). An
item counts in the week it was finished. An item that is open again, or in the
Removed state, does not count. One that was finished again counts in that
later week.

## Where to read more

- Documentation: https://ado-analytics.baytekdev.com/docs/
- Every view the extension ships with: https://ado-analytics.baytekdev.com/features/
- Release notes: https://ado-analytics.baytekdev.com/release-notes/

If a number on your screen does not match the rule on this page, tell us:
https://ado-analytics.baytekdev.com/support/ or support@baytekdev.com.
