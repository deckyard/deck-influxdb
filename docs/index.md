# @deckyard/influxdb

InfluxDB™ time-series client.

Add it with `jvc add @deckyard/influxdb` and import it with `import "@deckyard/influxdb/" as influxdb;`. Write measurements as
line-protocol points and query them back as parsed results, against both major
API generations: 1.x (`/write?db=...` + InfluxQL™) and 2.x
(`/api/v2/write?org=...&bucket=...` + Flux™). InfluxDB 3.x takes the 2.x
writes but has no Flux; query it with InfluxQL through a 1.x client. Built on
the [`http`](https://jennifer-lang.dev/modules/http.html) module, so it needs
the default `jennifer` binary. A request the server refuses, or answers with
an error, throws an `influxdb.InfluxdbError` (kind `"influxdb"`) with the
client's credentials redacted. Its `status` is the HTTP status of the
server's answer (0 when there was none) and `code` a 2.x error's code
(`unauthorized`, `not found`, `invalid`, ...), so a caller branches on them
instead of the message. The generic kinds go on as `http` threw them: a
socket failure (refused, reset, DNS, TLS) is a `net.NetError` (kind `"net"`,
with `reason`, `sent` and `replied`), a reached cap or a query reply past
`json`'s decoding caps is `"limit"`, a deadline `"timeout"` and an answer cut
short `"closed"`.

```jennifer
import "@deckyard/influxdb/" as influxdb;

# 1.x: database + optional Basic auth, InfluxQL.
def db as influxdb.Client init influxdb.client("http://localhost:8086", "metrics");
def p as influxdb.Point init influxdb.field(
    influxdb.tag(influxdb.point("cpu"), "host", "server01"), "value", 0.64);
influxdb.write($db, [$p]);
def r as influxdb.Result init influxdb.query($db, "SELECT last(\"value\") FROM cpu");

# 2.x: org + bucket + token, Flux (3.x: writes only).
def db2 as influxdb.Client init influxdb.client2("http://localhost:8086", "myorg", "mybucket", "mytoken");
influxdb.write($db2, [$p]);   # same call - dispatches on the client version
def csv as string init influxdb.queryFlux($db2, "from(bucket:\"mybucket\") |> range(start:-1h)");
```

Runnable: [`examples/write.j`](https://github.com/deckyard/deck-influxdb/blob/main/examples/write.j).

## Guides

| Page | What it covers |
|---|---|
| [Client](client.md) | connecting to InfluxDB, tokens and the API versions |
| [Writing points](writing.md) | building points and writing them in the line protocol |
| [Querying](querying.md) | queries and reading their results |
| [Scope](scope.md) | what the deck covers and leaves out |

## Trademarks

InfluxDB™ is a trademark of InfluxData Inc. InfluxQL™, Flux™ and other product
and company names may be trademarks of their respective owners. They are used
only to identify the products this deck works with. This deck is an
independent project, not affiliated with, sponsored or endorsed by InfluxData
Inc.
