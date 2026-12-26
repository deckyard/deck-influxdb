# Writing points

A `Point` is built with value-semantic builders; each returns a fresh `Point`. Field types are carried as pre-rendered line-protocol fragments,
so one point can mix float, integer, string, and boolean fields (Jennifer maps
are homogeneous, so a single typed map could not).

| Call | Returns | |
| ---- | ------- | - |
| `influxdb.point(measurement)` | `Point` | start a point (no tags/fields yet) |
| `influxdb.tag(p, key, value)` | `Point` | add an indexed string tag |
| `influxdb.field(p, key, value)` | `Point` | add a **float** field |
| `influxdb.intField(p, key, value)` | `Point` | add an **int** field (line-protocol `i` suffix) |
| `influxdb.stringField(p, key, value)` | `Point` | add a **string** field (quoted, escaped) |
| `influxdb.boolField(p, key, value)` | `Point` | add a **bool** field |
| `influxdb.at(p, unixNanos)` | `Point` | set an explicit timestamp (nanoseconds) |
| `influxdb.atTime(p, t)` | `Point` | set the timestamp from a `time.Time` |
| `influxdb.line(p)` | `string` | render one line-protocol line (throws if no fields) |
| `influxdb.write(c, points)` | | write a `list of Point` to the database |

Line-protocol escaping is automatic: measurement names escape space and comma;
tag keys/values and field keys escape space, comma, and `=`; string field
values are double-quoted with `"` and `\` escaped. A backslash before one of
those characters, before another backslash or at the end of a name or tag is
doubled, so a value cannot undo the escaping; any other backslash is kept as
is (InfluxDB 1.x stores `\\` literally). Some points are not line protocol,
so the builders, `line` and `write` throw `influxdb` for them: no fields, an
empty measurement or one starting with `#` (a comment line the server would
drop), an empty tag or field key, or a newline anywhere. A tag with an empty
value is left out, as the official clients do. The line protocol is identical
across API generations, so `line` is version-agnostic.

`write` dispatches on the client's `version`: a 1.x client posts to
`/write?db=...&precision=ns` with optional Basic auth; a 2.x client posts to
`/api/v2/write?org=...&bucket=...&precision=ns` with an `Authorization: Token
<token>` header. Either throws on a non-2xx response with the status and the
server's message (1.x `{"error": ...}`, 2.x `{"message": ...}`), cut to 512
characters, control characters replaced, and the token or password redacted.

```jennifer
def p as influxdb.Point init influxdb.point("cpu");
$p = influxdb.tag($p, "host", "server01");
$p = influxdb.field($p, "value", 0.64);
$p = influxdb.intField($p, "cores", 8);
influxdb.line($p);   # cpu,host=server01 value=0.64,cores=8i
```
