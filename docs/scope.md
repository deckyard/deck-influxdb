# Scope

- **Both API generations.** 1.x line protocol + InfluxQL (`client` /
  `clientWith`, `query`) and 2.x org/bucket writes + Flux (`client2`,
  `queryFlux`), sharing the line protocol and `Point` builders. InfluxDB 3.x
  takes `client2` writes; it has no Flux, so query it through `client` with
  InfluxQL.
- **Nanosecond write precision** (`precision=ns`); a point's timestamp is an
  integer nanosecond value (or a `time.Time` via `atTime`).
- **1.x query cells are stringified.** The `Result` keeps rows homogeneous
  (`list of list of string`) rather than exposing a typed cell union; convert
  numeric columns yourself.
- **Flux returns raw annotated CSV.** `queryFlux` returns the response body as a
  `string` for the `csv` module to parse, rather than a bespoke Flux-CSV
  decoder.
- **Auth: 1.x Basic auth, 2.x token.** Credentials ride in the `Authorization`
  header and are redacted from any raised error. TLS client certs are not wired;
  use a reverse proxy for those.

## See also

- [http.md](https://jennifer-lang.dev/modules/http.html) - the HTTP client this deck builds on.
- [prometheus.md](https://deckyard.github.io/deck-prometheus/) - the pull-based metrics sibling; its retrieval
  half shares this parsed-result shape.
- [modules/index.md](https://jennifer-lang.dev/modules/index.html) - the module catalog and import rules.
