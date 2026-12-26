# Client

One `Client` struct serves both generations, with a `version` discriminator
selecting which fields apply (stance 1: one module, one selectable backend).
A 1.x client carries `db` and optional Basic-auth `user` / `password`; a 2.x
client carries `org` / `bucket` and a `token`. Unused fields stay `""`.

```jennifer
export def enum Version { V1, V2 };

export def struct Client {
    url as string,          # base URL, e.g. "http://localhost:8086"
    version as Version,     # V1 (InfluxDB 1.x) or V2 (InfluxDB 2.x; 3.x writes)
    db as string,           # 1.x database name ("" for a 2.x client)
    user as string,         # 1.x Basic-auth username ("" for no auth)
    password as string,     # 1.x Basic-auth password
    org as string,          # 2.x organization ("" for a 1.x client)
    bucket as string,       # 2.x bucket ("" for a 1.x client)
    token as string         # 2.x API token ("" for a 1.x client)
};
```

| Call | Returns | |
| ---- | ------- | - |
| `influxdb.client(url, db)` | `Client` | 1.x: connect to a database, no authentication |
| `influxdb.clientWith(url, db, user, password)` | `Client` | 1.x: with HTTP Basic-auth credentials; a user name with a `:` is refused |
| `influxdb.client2(url, org, bucket, token)` | `Client` | 2.x (and 3.x writes): token auth, addressed by org + bucket |
