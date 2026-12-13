# AGENTS.md: local-persist

A Docker volume plugin written in Go. It creates named volumes that persist at a chosen
host path (`driver_opts: mountpoint`), creating the directory when needed. One binary in
`cmd/local-persist`, driver code in `internal/driver`, published as a container image to
GHCR. User docs are in the README and `wiki/`.

## Commands

These are what CI runs (`.github/workflows/ci.yml`); run them before saying anything is
done and paste the real output.

```bash
go vet ./...
go test -v ./...
go build -o /dev/null ./cmd/local-persist
```

`make test`, `make build` and `make binaries` (linux amd64 and arm64) wrap the same
steps.

## Code rules

- Linux only; the plugin runs under the Docker daemon, usually as root.
- Never change a test to make code pass. A failing test means the code is wrong. Never
  edit an assertion, an expected value or the setup a test checks, and never delete or
  skip a test. If a test itself looks wrong, stop and say why.
- Keep the plugin compatible with `docker volume create` and `docker volume prune`.
- Never commit built binaries (`bin/` is ignored).

## Branches and pull requests

- One change per branch and pull request, against `main`: `type/KEY-short-slug`, title
  `type: KEY imperative subject`. CI runs on every pull request.
- No `Co-Authored-By` lines. Never push to `main` without the owner's yes.

## What an AI tool must never do here

- Put a private address, login, personal name or internal note in any file: this
  repository is public.
- Report a security problem in a public issue; follow `SECURITY.md`.

## Forbidden outright

- Any recursive force delete, in any spelling.
- `git stash`, or any git command that throws away uncommitted work.

## Read when

| When you are about to...        | Read                              |
|---------------------------------|-----------------------------------|
| Change how volumes are created  | internal/driver/driver.go         |
| Change the image build          | Dockerfile                        |
| Change docs for users           | README.md and wiki/Home.md        |
| Handle a security report        | SECURITY.md                       |
