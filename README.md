# kimi_agent_production-ready-code-build-1

Production-ready build of **aegis-swarm**: a distributed WPA/WPA2 handshake-cracking swarm, functionally analogous to Hashtopolis. A Go orchestrator distributes hashcat jobs to worker agents, with a strategy engine and a critic feedback loop.

> **AUTHORIZED SECURITY RESEARCH ONLY.** aegis-swarm is intended exclusively for authorized penetration tests, red-team engagements, and lab research on networks you own or have explicit written permission to assess. Unauthorized interception or cracking of wireless networks is illegal in most jurisdictions.

## Contents

- `aegis-swarm/` — the Go module (Go 1.22): orchestrator REST API + critic loop + spawner, worker agent CLI, and internal packages for messaging, state, strategy, and the hashcat runner. See `aegis-swarm/README.md` for the full docs.
- `SPEC.md` — the full specification (domain types, layout, contracts)
- `plan.md` — build plan
- `aegis-swarm.tar.gz` — packaged copy of the module
- `stage/` — staging directory

## How it works

All inter-agent messaging is abstracted, so the system runs either against real Redis + NATS or fully in-memory (air-gapped test mode). Attack modes are dictionary, mask, and rules, against WPA-PBKDF2-PMKID+EAPOL hashes (hash modes 22000 / 22001). Dependencies are pinned in `go.mod`: `go-redis/v9` and `nats.go`; everything else is stdlib.

## Quickstart (air-gapped, in-memory)

```sh
cd aegis-swarm
make build
./bin/orchestrator --addr :8080 --store memory --bus memory
```

End-to-end demo (in-memory orchestrator + 4 simulated workers, synthetic WPA fixture):

```sh
make run-demo
```

With real Redis + NATS: `docker compose up -d redis nats`, then run the orchestrator with `--store redis://127.0.0.1:6379 --bus nats://127.0.0.1:4222`. See `aegis-swarm/README.md` for the API (`POST /jobs`, `GET /jobs/{id}`, `POST /jobs/{id}/halt`, `GET /healthz`) and worker usage.
