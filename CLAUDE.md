# tls-client-api

Standalone HTTP API that forwards requests through `tls-client` with a chosen fingerprint. Module
`github.com/bogdanfinn/tls-client-api`, default branch `master`, versions follow `tls-client`.

## Layout

- `cmd/tls-client-api/`: `main.go`, `config.dist.yml` (example config incl. `api_auth_keys`), `build.sh <version>`
  (cross compiles into `dist/`), `entrypoint.sh` (Docker)
- `internal/tls-client-api/api/`: route setup in `api.go` and one handler per file (`api/forward`, `api/cookies`,
  `api/free-all`, `api/free-session`, `api/ws/{connect,read,write,close,stats}`)
- `dist/`: built binaries per version
- `Dockerfile`: multi-stage build, `CGO_ENABLED=0`

## How it works

- Request and response types and the client creation come from `tls-client/cffi_src`, shared with the shared
  library. A change there changes this API's JSON contract too.
- Built on gosoline through a `replace` directive in `go.mod` (`Solem8s/gosoline`). That `replace` stays active;
  the commented `replace` directives for `fhttp`, `utls` and `tls-client` are for local development only.
- Requests are authenticated with the `X-API-KEY` header against `api_auth_keys`.

## Commands

- Build and vet: `go build ./... && go vet ./...`
- Run locally: `go run ./cmd/tls-client-api` with a config based on `config.dist.yml`

## Rules

- Keep the JSON contract backwards compatible.
- User-facing changes need a matching update in `tls-client-docs` (`standalone-api-application/`).
