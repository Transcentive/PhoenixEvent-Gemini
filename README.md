# PhoenixEvent

People working an organization's event together, divided into stations.
Multiple organizations, each with its own address, accounts and data.

The specification is in `docs/specification/`; the highest version number is
current. `docs/README.md` describes the design system, wireframes and roadmap
beside it.

**Status:** `STATUS.md` holds what is built, tested, deployed and waiting.

## Local setup on macOS (no containers)

Needs Go 1.25, Node.js 20 and PostgreSQL 16 from Homebrew running on port 5433.

```sh
./scripts/setup-local-db.sh    # once: role, database, backend/.env
./scripts/run-local.sh         # API on 8082, web client on http://phoenixevent.localhost:5174
```

The page at http://phoenixevent.localhost:5174/status shows **Ready** when the
web client reaches the API and the API reaches the database. The API applies
its migrations each time it starts.

## Checks

```sh
./scripts/check.sh             # format, vet, backend tests, web client types, tests and build
```

Backend tests that use a database run against `phoenixevent_test`, which
`scripts/test.sh` creates. They refuse any other database.

## Deployment

`docs/installation.md` covers the droplet: the one-time setup, the wildcard
certificate and nginx site, and `./scripts/deploy.sh`.
