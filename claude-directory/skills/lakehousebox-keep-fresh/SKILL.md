---
name: lakehousebox-keep-fresh
description: Keep a LakehouseBox table filling itself - a scheduled SQL sink that reads a URL (an API, a feed, open data) on a schedule and commits the rows, a derived scheduled SQL sink that keeps a table built from the catalog's own tables (a clean layer, a summary, the latest state), or an ingest sink that takes JSON rows posted by a device, webhook or job with a send-only key - with upserts by key, rejects and lag to watch. Builds on the lakehousebox skill.
---

# Keep a table filled

The `lakehousebox` skill has the ways in and the general rules. A **sink** commits what one source sends into a table: LakehouseBox
turns what arrives into Iceberg commits on a rolling policy, so nothing of the person's has to keep running.

## First decision: who sends the data

| the data | use | read next |
|---|---|---|
| sits at an http(s) URL LakehouseBox can fetch (an API, a JSON or CSV feed, open data) | a **scheduled SQL** sink: one DuckDB SELECT run on a schedule | [scheduled-sql](https://lakehousebox.com/docs/scheduled-sql/index.md) |
| is sent by something: a device, a webhook, a job | an **ingest** sink: one HTTPS intake, JSON arrays, a send-only key | [ingest](https://lakehousebox.com/docs/ingest/index.md) |
| arrives as files a device drops | an upload-only key, then imports: the `lakehousebox-load-data` skill | |
| is already in tables of this catalog, and needs cleaning, joining or summarising | a **derived** scheduled SQL sink: one DuckDB SELECT over the catalog's own tables, run on a schedule | [scheduled-sql](https://lakehousebox.com/docs/scheduled-sql/index.md), "Reading the catalog's own tables: derived sinks" |

## A derived sink: transform inside the catalog

Build a clean or summary layer here rather than with an engine on the person's machine: a sink whose query names tables of
its own catalog (`namespace.table`) keeps a table derived from them. Three limits shape the design before any query is
written:

- **Its own catalog only** (`400 catalog_not_this_sinks`): copy what you need from another catalog into this one first.
- **Tables or URLs, not both**: load the source into a table with one sink, derive from it with another.
- **Order by offset**: there is no "run B after A"; give the sink that reads first the earlier offset in the hour, with a
  few minutes between them. A run has at most 60 s of compute.

## Scheduled SQL: LakehouseBox fetches

On for every organisation on the free plan (two sinks; `lhbox usage --full` shows the limit `sql_sinks`). A catalog made
with `lhbox new` gets it when a person claims it: until then `lhbox sink preview --sql @query.sql` runs the query once (nothing written)
and create answers `403 claim_required`.

```sh
lhbox sink preview --catalog analytics --sql @quakes.sql --limit 3        # runs once, writes nothing: rows and types
lhbox sink create --catalog analytics --name docs_quakes --table docs_example.quakes \
    --sql @quakes.sql --every 1h --offset 7m --create-table --paused
lhbox sink run docs_quakes --wait                                          # one run now, until committed
lhbox sink runs docs_quakes                                                # state, rows, requests, bytes, errors
lhbox sink resume docs_quakes                                              # then it runs on its schedule (UTC)
```

- The query is **one DuckDB SELECT over http(s) sources**, run on LakehouseBox's executor; preview it first, create it
  `--paused`, run it once, then resume.
- **Sources that need an API key** take a *connection*, so the key never sits in the SQL
  ([scheduled-sql](https://lakehousebox.com/docs/scheduled-sql/index.md), "connections").
- One minute is the shortest schedule.

## Ingest sink: something sends

```sh
lhbox sink create --catalog garden --table sensors.readings --name garden_readings --save ~/garden-sink.json
lhbox sink send rows.json --send-key-file ~/garden-sink.json     # a test send as the producer: a JSON array of rows
lhbox sink get garden_readings                                                    # lag, last roll, rejects
```

- **The table must exist first**, and a format-version 2 table must be unpartitioned (version 3 may be partitioned by
  time). Several sinks may feed one table when each appends (no key, no replace mode; at most 8): one per source,
  each failing on its own. A sink with a key or one that replaces the table has it to itself.
- **The send key** can only send to that sink: give it to the producer, never the catalog's key. `--save` writes it
  to a file and never prints it.
- **Rows are committed on a roll** (every 300 s by default, sooner on size or inactivity), so a send is not a row yet:
  `lhbox sink get <sink>` shows what is waiting and what was rejected, with the reason.
- **One row per key, not per send**: `--key COL` makes each roll replace rows that share the key (an upsert); `lhbox
  sink dedupe` cleans a table that collected duplicates before the key was set.

## Finish: describe it (required)

A table that fills itself is read by people who never saw it created. A sink is not done until its table is described
and the catalog's AGENTS.md says what refreshes it:

```sh
lhbox table document garden.sensors.readings --doc "One row per reading, posted by the gateway every 60 s" \
    --column ts="When the reading was taken (UTC)"
lhbox catalog agents-md garden                             # is there one?
lhbox catalog agents-md garden --set AGENTS.md             # write or update it: its Freshness section names the sink
```

The AGENTS.md template (where to start, structure, joins, caveats, freshness, attribution) is in the `lakehousebox`
skill's agent-setup reference, "Finish: leave notes for the next reader". Over MCP, `document_table` and
`set_agents_md` do the same.

## References

- [scheduled-sql](https://lakehousebox.com/docs/scheduled-sql/index.md): the query, connections for API keys, the table, the schedule, every
  command, the errors, the account page.
- [ingest](https://lakehousebox.com/docs/ingest/index.md): the send key and route, the roll, keys and upserts, rejects, costs.
- [ingest-geometry](https://lakehousebox.com/docs/ingest/geometry/index.md): points and shapes into a geometry column.
- [ingest-index-rules](https://lakehousebox.com/docs/ingest/index-rules/index.md): files in the file bucket that become rows of a table.
- [ingest-devices](https://lakehousebox.com/docs/ingest/devices/index.md): devices that cannot set headers, the device route, the mapping and presets.
