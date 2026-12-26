# Querying

```jennifer
export def struct Series {
    name as string,                       # measurement name
    tags as map of string to string,      # GROUP BY tag set ({} if none)
    columns as list of string,            # column names, e.g. ["time", "value"]
    values as list of list of string      # rows, one stringified cell per column
};
export def struct Result {
    series as list of Series              # flattened across every statement
};
```

`influxdb.query(client, influxql)` runs an InfluxQL statement against `/query`
and parses the tabular JSON into `Series` (the same read-a-parsed-result shape
as [`prometheus`](https://deckyard.github.io/deck-prometheus/)'s retrieval half). Every cell is
stringified: `time` comes back as its RFC 3339 string, numbers via their
shortest form, booleans as `"true"` / `"false"`, and JSON `null` as `""` - so a
homogeneous `list of list of string` can hold a row of otherwise mixed-type
columns. Convert a cell you know is numeric with `convert.toFloat`. A
per-statement or top-level `error` in the response throws
an `InfluxdbError` with `status` 0 (the server answered 200 and reported the
error in the result). The statement goes in the POST body (`q=...`), not
the URL, so it stays out of proxy and access logs. A result the server cut at
its row limit (`"partial": true`) comes back as far as it goes, without a
flag: page with `LIMIT` / `OFFSET` for large results.

```jennifer
def r as influxdb.Result init influxdb.query($db, "SELECT value FROM cpu");
for (def s in $r.series) {
    for (def row in $s.values) {
        # row[0] = time (string), row[1] = value (stringified number)
    }
}
```

## Flux (2.x)

`influxdb.queryFlux(client2, flux)` runs a Flux script against a 2.x client's
organization (`POST /api/v2/query?org=...` under `application/vnd.flux`).
InfluxDB answers a Flux query with annotated CSV (RFC 4180 with
`#datatype` / `#group` / `#default` header rows), not JSON, so `queryFlux`
returns the response body verbatim as a `string`; parse it with the
[`csv`](https://jennifer-lang.dev/modules/csv.html) module. (The JSON-parsing `query` / `Series` / `Result` shape
is the 1.x InfluxQL path.)

```jennifer
def db2 as influxdb.Client init influxdb.client2("http://localhost:8086", "myorg", "mybucket", "mytoken");
def csv as string init influxdb.queryFlux($db2,
    "from(bucket:\"mybucket\") |> range(start:-1h) |> filter(fn:(r) => r._measurement == \"cpu\")");
```
