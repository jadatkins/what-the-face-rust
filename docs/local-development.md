# Local Development Setup

This guide gets a new developer from a fresh checkout to a passing `cargo test` run.

## Prerequisites

### 1. Rust toolchain and Loco CLI

This project uses [mise](https://mise.jdx.dev/) to pin tool versions (see `mise.toml`):

```sh
mise install
```

This installs the Rust version this project targets, plus the `loco` and
`sea-orm-cli` cargo tools used for scaffolding and database work.

If you prefer a different toolchain/version manager, just make sure you have
equivalent tools available on your `PATH`:

- Rust (see `mise.toml` for the version)
- `loco` CLI (`cargo install loco`)
- `sea-orm-cli` (`cargo install sea-orm-cli`)

### 2. PostgreSQL

You need a PostgreSQL server listening on `localhost:5432`. Any of the
following work:

- [Postgres.app](https://postgresapp.com/) (macOS) — after installing, add its
  `bin` directory to your `PATH` so `psql`/`createdb`/etc. are available, e.g.
  in `~/.zprofile`:

  ```sh
  export PATH="/Applications/Postgres.app/Contents/Versions/latest/bin:$PATH"
  ```

- Homebrew (`brew install postgresql@16 && brew services start postgresql@16`)
- Docker (`docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres`)

## One-time database bootstrap

The app connects as a Postgres role named `loco` (see `config/development.yaml`
and `config/test.yaml`). Create that role and the two databases it needs —
one for local development, one for the test suite:

```sh
psql -d postgres -c "CREATE ROLE loco WITH LOGIN PASSWORD 'loco' CREATEDB"
createdb -O loco rest-api_development
createdb -O loco rest-api_test
```

## Day-to-day commands

```sh
cargo test                         # run the test suite
cargo loco start                   # run the dev server (http://localhost:5150)
```
