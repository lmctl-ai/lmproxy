# AGENTS.md

lmproxy embeds the Squid 7 engine (forward proxy, SSL-bump, URL and HTTP parsers) as one scriptable CLI and proxy daemon and lmscript host. Source is in `cpp/`, tests in `tests/`, SDK pins in `sdk.lock` and `squid.lock`.

## Relationships

```repo-map
repo: lmctl-ai/lmproxy
depends_on: lmctl-ai/lmcode-cpp   # sdk.lock pin
```

## Start here

Read [durable-memory/index.md](durable-memory/index.md) first. It lists the chapters (architecture, build and test, status, open items). Then read [README.md](README.md) for usage.

## Build and test

```sh
scripts/sync-squid.sh   # fetch the pinned Squid source (git-ignored)
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
./test.sh               # needs lmscript (npm i -g @lmctl-ai/lmctl) and python3
```

## Rules for agents

- Keep changes small and focused; match the style of the surrounding code.
- Run the repository's tests before committing; do not weaken or delete tests to make them pass.
- Do not commit secrets, credentials, tokens or build output.
- Do not edit generated files (schemas, signatures, indexes) by hand; regenerate them with the repository's scripts.
- Update the matching durable-memory chapter when behavior, build steps or status change.
- Do not change CI workflows unless that is the task. Never force-push.
