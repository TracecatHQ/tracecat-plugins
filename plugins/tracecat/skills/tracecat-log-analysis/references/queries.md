# Queries

## DuckDB

`duckdb` reads files in place, with no import step:

```bash
duckdb -c "DESCRIBE FROM 'events.csv'"
duckdb -c "SELECT src_ip, count(*) AS n FROM 'events.csv' GROUP BY ALL ORDER BY n DESC LIMIT 20"
duckdb -c "FROM read_json_auto('alerts.ndjson') LIMIT 5"
duckdb -c "SELECT * FROM 'logs/*.parquet' WHERE ts > now() - INTERVAL 1 DAY"
duckdb -csv -c "..." > out.csv          # or -json, -markdown
```

- `json` is built in, and `inet` and `fts` are preloaded:
  `host('10.0.0.5/24'::INET)`, `'10.0.0.5'::INET <<= '10.0.0.0/8'::INET`.
- Parse JSON columns with `col->>'$.field'` and `json_extract`.
- `regexp_extract(line, '(\d+\.\d+\.\d+\.\d+)', 1)` pulls fields out of raw log lines read with
  `read_csv('app.log', columns={'line': 'VARCHAR'}, delim=E'\x01', header=false)`.
- Write a working set with `CREATE TABLE t AS FROM ...` in a file database
  (`duckdb /tmp/case.duckdb`) to query it repeatedly.

Timelines and outliers:

```sql
-- Events per 5 minutes per user
SELECT time_bucket(INTERVAL 5 MINUTE, ts::TIMESTAMP) AS bucket, user, count(*) AS n
FROM 'events.csv' GROUP BY ALL ORDER BY bucket;
-- First and last sighting of each source IP
SELECT src_ip, min(ts) AS first_seen, max(ts) AS last_seen, count(*) AS n
FROM 'events.csv' GROUP BY src_ip ORDER BY first_seen;
-- Rare values: user agents seen fewer than 3 times
SELECT user_agent, count(*) AS n FROM 'events.csv' GROUP BY ALL HAVING n < 3;
```

## yq and jq

`yq` reads YAML, JSON, XML, TOML, CSV, and TSV. `jq` handles JSON where it is installed.

```bash
yq '.spec.template.spec.containers[].image' deploy.yaml
yq -o json config.yaml                          # YAML to JSON
yq -p json -o yaml '.' data.json                # JSON to YAML
yq -p xml -o json '.' report.xml
yq -p csv -o json '.' rows.csv
yq '.detection' sigma-rule.yml
yq -p json '.items[] | select(.severity == "high") | .id' alerts.json
jq -r '.[] | [.ts, .user, .action] | @tsv' audit.json
```

`yq -i` edits files in place. Use it only on copies you created.

## Python

The standard library covers the rest:

```python
import collections, csv, ipaddress, json, sqlite3, statistics

rows = list(csv.DictReader(open("events.csv", newline="")))
collections.Counter(r["user"] for r in rows).most_common(10)
[json.loads(line) for line in open("alerts.ndjson")]
ipaddress.ip_address("10.0.0.5").is_private
statistics.quantiles(durations, n=100)[98]    # p99
```

There is no pandas. Reach for DuckDB before installing packages, which needs internet access.
