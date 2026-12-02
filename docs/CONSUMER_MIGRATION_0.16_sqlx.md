# Moving SQL clients to FlowFabric 0.16

FlowFabric 0.16 uses SQLx 0.9.1. The SQLite backend bundles SQLite 3.54
or newer, which fixes RUSTSEC-2026-0459. SQLx 0.9.1 requires Rust 1.94
or newer.

An application that passes a connection pool to `PostgresBackend::from_pool`,
uses `ff_backend_postgres::PgPool`, or handles a SQLx error from FlowFabric
must use the same SQLx release line. This also applies to SQLite test
fixtures that take a `sqlx::SqlitePool` from `SqliteBackend::pool_for_test`.

For a PostgreSQL application using Tokio and the existing WebPKI roots,
update the manifest to the following versions and features.

```toml
[dependencies]
ff-backend-postgres = "0.16"
sqlx = { version = "0.9.1", default-features = false, features = ["postgres", "runtime-tokio", "tls-rustls-ring-webpki"] }
```

The `runtime-tokio` and `tls-rustls-ring-webpki` features replace the former
`runtime-tokio-rustls` feature. Keep any SQL type features your application
uses, such as `uuid` or `json`.

FlowFabric 0.15 enabled the `chrono` codec through Cargo feature unification.
Applications that bind or decode `chrono::DateTime` or `chrono::NaiveDateTime`
must explicitly enable `sqlx/chrono` in 0.16. Add `"chrono"` to the `features`
list on the application's direct `sqlx` dependency.

For SQLite, use the `sqlite` and
`runtime-tokio` features and update any direct `libsqlite3-sys` pin to
`>=0.39, <0.41`. Regenerate the application lockfile and run its database
tests.

SQLx 0.9 accepts static SQL strings directly. Keep application values in
`.bind(...)` parameters. Use `sqlx::QueryBuilder` for generated statements
and `push_bind` for values.
