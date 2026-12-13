---
name: lakehousebox-hosted-agents
description: Create a LakehouseBox hosted agent - a prompt LakehouseBox runs next to the person's data, on demand, on a schedule or when a table gets new data, that reads their catalogs with SQL, writes its results to tables, keeps notes between runs and flags what only the owner can decide - to predict and score itself, watch and decide, keep data healthy or report; test it before it sends anything, read what each run did, talk to it to approve the changes it proposes, let others in the organisation ask it questions, have it propose fixes to scheduled SQL sinks, or give it oversight of the organisation. On for every organisation. Builds on the lakehousebox skill.
---

# Hosted agents: a prompt LakehouseBox runs next to the data

The `lakehousebox` skill has the ways in. A hosted agent runs **on LakehouseBox**, not on the person's machine: their
computer can be off. It acts through an identity of its own that reads exactly the catalogs its definition names.

**On for every organisation**: as many agents as you need and 30 million tokens a month, free. An
organisation made with `lhbox new` gets them once a person claims it (`403 claim_required` until then).

## What an agent is for

Most people first think of a weekly email summary; that is the least of it. Pick the pattern before writing the prompt:

| pattern | what it does | what it uses |
|---|---|---|
| **predict and score itself** | makes a call before the outcome is known, stores it, scores it when the outcome arrives | `insert_select` into its own table, runs on new data (`--on-commit`), memory topics |
| **watch and decide** | looks at new data and decides what to do, or asks | `--on-commit` with `--on-commit-if "SQL"`, `flag_owner`, `notify_owner` |
| **keep data healthy** | checks that feeds arrive and agree with their source; proposes a fix | `run_sql` checks, `note`/`resolve`, `flag_owner` |
| **report** | summarises and emails, or keeps a page up to date | `notify_owner`, `publish_artifact` |

Who does what: the assistant builds, scheduled SQL fetches and transforms (`lakehousebox-keep-fresh`), the hosted agent
runs and decides, a person approves. Not for an agent: collecting many web pages (scheduled SQL, then the agent reads
the table), Python or heavy models (run them elsewhere; the agent reads the results), replaying years of history
(your own compute), alerts within seconds (a schedule is at most hourly; new data starts a run within a few
minutes), POSTing to the web (an MCP integration).

**Templates**: "+ New agent" on the account page starts from Report, Watch, Predict, Data quality, Intake or Custom;
each fills in an instruction, a schedule, memory topics and email to edit before saving. It stays on the agent as a
label (`template`) and grants nothing. Report and Watch only observe: `--write` on one is refused
(400 `template_does_not_write`).

## The default path

```sh
lhbox agent create garden_morning --prompt @prompt.md --catalog garden \
    --schedule "0 8 * * *" --tz Europe/Madrid --state-key journal --notify-owner
lhbox agent run garden_morning --dry-run --wait        # a test run: what it would do, nothing sent
lhbox agent run garden_morning --wait                  # a real run
lhbox agent show garden_morning                        # definition, schedule, memory, last run
```

- **Write the prompt as a task for someone who has never seen the data**: which tables, what to compute, what is
  worth telling the person, what to do when there is nothing new. Read the catalog's AGENTS.md first and point the
  prompt at it.
- **Always a test run first** (`--dry-run`): it runs for real, but its email and memory writes are recorded in the run
  instead of performed, and its integrations offer only read-only tools. It does not count against the runs per day.
- **Give it the fewest catalogs** it needs; it can read nothing else.
- **`--state-key`** names a value it keeps between runs (a journal, the last value it reported), so it can say what
  changed rather than repeat itself.
- **Supervise it by talking**: `lhbox agent brief <name>` says what needs the owner; `lhbox agent talk <name> "…"`
  gets an answer and maybe a proposed change, which changes nothing until the owner's next message says yes.
- **Let others ask it** (its creator or an admin): on its page, "Who else can ask it", everyone in the organisation or
  named people (`PUT /v1/agents/<name>/ask-sharing`). They ask on its page or over MCP (`talk_to_agent`, which asks when they do not manage it). Ask only looks:
  read tools, no email, rows, memory or proposals; the conversation is the asker's alone and charged to their tokens.
  An asker must read every catalog the agent reads.
- **Looking after sinks**: name scheduled SQL sinks in its definition (`maintain_sinks`, `catalog.sink_name`, up to
  10) and its runs can read them, preview a new query and `propose_sink_change` (update, pause, resume, restore). It
  never changes a sink: a person who may change that sink applies the proposal on the agent's page.
- **Oversight** (governance or security agents): an admin, signed in as themselves, gives one job agent read on the
  organisation's system catalog (audit, other agents' runs): Setup › Oversight on its page, or
  `PUT /v1/agents/<name>/oversight` with `{"confirm": "all_catalogs"}`; `DELETE` removes it. After that only admins
  change it, run it or read its runs.
- `lhbox agent update <name>` changes any part (a new version each time); `--pause` and `--resume` stop and restart
  the schedule; `lhbox agent delete <name> --yes` removes it, and its runs stay readable.

## What it can do in a run, and the limits

It reads its catalogs' tables and AGENTS.md, runs read-only SQL, keeps small values between runs, appends rows to
tables its definition names (`--write`), fetches from hosts it names (`--allow-host`), emails the owner and its
subscribers (once per run, five times a day) and uses the tools of connected MCP servers it is allowed. The defaults
per organisation: 30,000,000 tokens a month, the shortest schedule hourly; one run at most 400 s and 30
tool calls ([hosted-agents](https://lakehousebox.com/docs/hosted-agents/index.md), "Limits").

## References

- [hosted-agents](https://lakehousebox.com/docs/hosted-agents/index.md): creating one, what a run may do, models, schedules, test runs, run
  records, talking to it and proposals, letting others ask, sinks it looks after, oversight, integrations (MCP
  servers), limits.
