# User guide: daily work

**For:** the person who reads the reports and makes the decisions. It assumes a working installation
([Getting started](Getting-Started)). Each section follows the same order: purpose, where to find it, how to use
it, what to expect, security effect, what to check when it does not work.

## The watch board and daily runs

**Purpose.** One page that tells you whether the SIEM is healthy and what is waiting for you.

**Where.** The start page after sign-in; one card per environment.

**How it works.** A run happens on the schedule (one or more times a day, selectable weekdays) or when you
press **Run check now**. The time window is *since the last successful run*, so a Monday run covers the weekend
and nothing is analysed twice. `window_min_hours` applies when there is no earlier report, `window_max_hours`
caps a long gap. On the environment page you can choose a fixed window instead (24 hours, 72 hours, 7 days).

Each run has two parts:

1. **Deterministic collection**, independent of the model: last alert time and empty hours, indexer health and
   disk, manager daemons, agents, level distribution, high-level groups, comparison with the previous window,
   rules seen for the first time in 14 days, watched rules, vulnerabilities.
2. **AI diagnosis**: the model reads that summary and your knowledge base, looks deeper with read-only tools and
   submits a structured report.

**Expect.** A health state per environment (Healthy, Warning, Critical, Error), counters for alerts, real
incidents and unreviewed findings, the number of waiting questions and proposals, and the time of the next run.

**Security effect.** Starting a run needs the admin role. A run only reads from Wazuh.

**If it does not work.** No report at the scheduled time: the container must be running at that time, the
schedule must be enabled, and `TZ` must be right. "Busy" on the button: a run for that environment is already
active. More in [Troubleshooting](Troubleshooting).

## Reading a report

| Section | What it tells you |
|---|---|
| Summary | the model's conclusion in a few lines; if the model failed, a deterministic summary built from the health flags, and it says so |
| Infrastructure | is the SIEM itself working: indexer, disk, agents, daemons, silence |
| Findings | one card per issue: label, severity, evidence, recommendation, sometimes a rule draft |
| Questions from the assistant | what only you can know ("was this login yours?") |
| Knowledge base proposals | what the model suggests remembering; inactive until approved |
| Data | the numbers behind it, from deterministic queries |
| Collection errors (blind spots) | queries that failed; the affected section is empty, which is not the same as clean |
| AI tool calls | which queries the model ran, for traceability |

Finding labels: *Real incident*, *Investigate*, *Detection gap*, *False positive*, *Baseline increase*,
*Measurement*, *Expected*, *Correction*. Health comes before alerts on purpose: a quiet report from a SIEM that
stopped receiving data is the worst case, and the infrastructure section is where you see it.

Every finding and question has a **Copy** button that puts the evidence, recommendation and commands on the
clipboard as plain text for a ticket, a mail or a terminal.

## Findings and the recommendations inbox

**Purpose.** Go through what needs a decision, one item at a time, without opening every report.

**Where.** **Recommendations** in the menu.

**How to use it.**

1. Read the finding and its evidence. If it lists *Checks to run on the servers*, those are exact read-only
   commands; copy them, run them, and keep the output for your decision.
2. Set the status: *Acknowledged / working on it*, *False positive*, *Closed* or *Known noise (baseline)*. Add a
   note; the next run reads it.
3. **Later** moves to the next item without deciding.

**Expect.** The same issue found in several runs appears once, and one decision settles every occurrence. A
later finding is only closed by an earlier decision when it is about largely the same rules. *Known noise
(baseline)* also creates a knowledge-base entry. Items waiting longer than seven days are marked, and a weekday
reminder can list them (`notify.on_pending`).

**Security effect.** Decisions need the admin role and are written to the audit trail. A viewer can read the
inbox but not decide.

## The knowledge base

**Purpose.** The installation's memory. It is given to the model as context on every run, which is why the
second week is better than the first.

| Kind | Use it for |
|---|---|
| Context | facts about the environment |
| Known noise (baseline) | "rule 31101 from the scanner is normal up to 6,000 a day", with what would make it abnormal |
| Decision | "do not recommend closing Jenkins to the Internet; accepted risk" |
| Open item | something you are still working on |
| Request / note for next run | "look closely at SSH attempts on db01 tomorrow" |
| Lesson learned | a mistake not to repeat |
| Answer | your reply to a question from the assistant (created automatically) |
| Rule draft | a proposed Wazuh rule; see [Rule lifecycle](Rule-Lifecycle) |

**How decisions affect later runs.**

- An **active** entry is context for every following run: the model stops reporting known noise as an incident
  and stops suggesting what you rejected.
- A **proposal** from the model (or from an MCP client) has no effect until you press **Approve**. **Reject**
  tells the model not to propose it again.
- An active baseline entry also keeps the [Watch](Watch) from notifying about that rule, except for critical
  events.
- The knowledge base is never pruned by retention. Back it up: [Backup](Backup).

Bring existing notes with **Import / export** (TXT, CSV or YAML templates, with a preview) or
`python -m app.kb`; importing twice creates no duplicates. Formats: [Features](Features).

**Security effect.** Changing the knowledge base needs the admin role. What you write there is sent to the
model on every run (masked like everything else), so do not store credentials in it.

## Investigating a finding

1. Start from the evidence on the finding: rule, agents, first and last seen, source IPs, a sample line.
2. Check the **Data** section for the wider picture: is this rule new, did its volume change, which other rules
   fired on that agent.
3. Run the listed server checks if there are any.
4. For further questions use the same read-only tools from your own assistant over [MCP](MCP): alert search,
   timeline of a rule, IP profile, correlation ±30 minutes around an event, agent and rule information, logtest.
5. Record the outcome as a status and a note. If it is a real incident, create an incident record (below).

With extra sources configured (Prometheus, Loki, Kubernetes), the model and MCP can also check pod restarts,
OOM kills and service logs around the alert. Read-only; secrets and configmaps are never read.

## Incident record drafts

**Purpose.** Turn a finding into a written incident record without retyping the evidence.

**How.** **Incident draft** on a finding. The model collects exact times, agents and counts with read-only
tools and fills your template: timeline, root cause, impact, evidence queries, actions. What it cannot establish
stays as "…". Edit it, download it, or open it as a Zammad ticket or a Jira issue if those are configured.

**Security effect.** The record contains real values. A ticket sends them to that ticket system. The draft is
the model's reading of the evidence; a person must check it before it becomes a record.

## The monthly audit report

**Purpose.** A summary of a month's monitoring activity for a review meeting.

**Where.** **Audit report** in the environment menu; PDF or Markdown.

**Contents.** Alert volume, runs, findings and your decisions, rule changes (who, when, what was lowered), SIEM
outages seen by the liveness check, agent coverage, vulnerability SLA. No AI is involved; the same month always
gives the same report.

**Limits.** It covers what this application observed and recorded. Months without stored runs are empty. It
supports an ISO 27001 or ISMS review as evidence of monitoring activity; it does not show conformity by itself.

## Noise map

**Where.** **Noise map** in the environment menu, without AI. It shows the busiest rules of the last 1, 7, 14 or
30 days, their share of all alerts and of the high-level band, and candidates for a level reduction. From a rule
you can ask the next run for a draft or create a skeleton draft yourself. Details: [Features](Features).

See also: [Rule lifecycle](Rule-Lifecycle) · [Watch](Watch) · [Scenarios](Scenarios) · [FAQ](FAQ)

*Applies to 0.10.1 · reviewed 2026-11-11*

---

[English](User-Guide) · [Türkçe](User-Guide-TR)
