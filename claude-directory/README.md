# LakehouseBox for Claude

The LakehouseBox connector (`https://mcp.lakehousebox.com/mcp`) and the skills that teach the service. LakehouseBox keeps analytical data as Apache Iceberg tables, operated in Germany; https://lakehousebox.com/docs/skills/ has the rest.

## Skills

- `lakehousebox`: Work with LakehouseBox (lakehousebox.com), the managed Apache Iceberg service operated in Europe. Connect an agent through the lhbox CLI, the MCP server or plain DuckDB (or start with no account: lhbox new), read and write its catalogs, and read anyone's public catalog with no account. Load it for any LakehouseBox task; the use-case skills, such as lakehousebox-portolan, build on it.
- `lakehousebox-load-data`: Load data into LakehouseBox tables - CSV, Parquet, GeoParquet or anything DuckDB reads - as one commit per load, append the next batch of files, describe what was loaded, and keep files that are not tables (photos, rasters, archives) in the catalog's file bucket, including from devices that only drop files. Builds on the lakehousebox skill.
- `lakehousebox-keep-fresh`: Keep a LakehouseBox table filling itself - a scheduled SQL sink that reads a URL (an API, a feed, open data) on a schedule and commits the rows, a derived scheduled SQL sink that keeps a table built from the catalog's own tables (a clean layer, a summary, the latest state), or an ingest sink that takes JSON rows posted by a device, webhook or job with a send-only key - with upserts by key, rejects and lag to watch. Builds on the lakehousebox skill.
- `lakehousebox-hosted-agents`: Create a LakehouseBox hosted agent - a prompt LakehouseBox runs next to the person's data, on demand, on a schedule or when a table gets new data, that reads their catalogs with SQL, writes its results to tables, keeps notes between runs and flags what only the owner can decide - to predict and score itself, watch and decide, keep data healthy or report; test it before it sends anything, read what each run did, talk to it to approve the changes it proposes, let others in the organisation ask it questions, have it propose fixes to scheduled SQL sinks, or give it oversight of the organisation. On for every organisation. Builds on the lakehousebox skill.
- `lakehousebox-portolan`: Read or host Portolan geospatial catalogs (STAC, GeoParquet, Cloud-Optimized GeoTIFF) on LakehouseBox. Reading needs no account - from the catalog's AGENTS.md or catalog.json to SQL over each vector collection's Iceberg table in DuckDB, with the spatial patterns that keep it fast. Hosting covers portolan push, publishing the folder, rashid checks and the Iceberg tables. Builds on the lakehousebox skill.
- `lakehousebox-home-assistant`: Move a Home Assistant's history into LakehouseBox and keep it flowing in - the recorder's last 10 days of states and its hourly long-term statistics into Iceberg tables (no account needed to start, lhbox new), then the person claims the catalog and every state change is posted once a minute by rest_command and one automation. Use when someone wants to keep, move, back up or query Home Assistant history, energy or sensor data for longer than the recorder keeps it. Builds on the lakehousebox and lakehousebox-keep-fresh skills.

## Where it connects

The connector, and the commands and DuckDB statements the skills give the agent, reach these services only:

| address | what goes there |
|---|---|
| `https://mcp.lakehousebox.com/mcp` | the connector: tool calls (listing tables, SQL, reading files; writes only when you approved write) |
| `https://api.lakehousebox.com` | the `lhbox` CLI (sign-in approval, catalogs, tables, loading the person's files) and the description of a public catalog, read with no account |
| `https://catalog.lakehousebox.com` | the Iceberg catalog that DuckDB and other engines read and write tables through |
| `https://s3.lakehousebox.com` | the tables' and files' storage, read (and written, with an account) by DuckDB and the CLI |
| `https://public-catalog.lakehousebox.com`, `https://public-s3.lakehousebox.com` | a public catalog attached by name with no account, and its files, through a CDN |
| `https://extensions.duckdb.org` | DuckDB's own extensions (iceberg, httpfs, spatial), downloaded the first time each is used |

The first four are LakehouseBox's services, run in Germany. Beyond these, a skill reaches only a source the person
names, such as the URL of a file to import. What LakehouseBox keeps, and for how long, is in its
[privacy policy](https://lakehousebox.com/legal/privacy/).
