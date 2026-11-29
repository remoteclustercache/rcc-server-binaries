# rcc-server — Linux (x86_64)

Prebuilt binaries for Linux. See the [top-level README](../README.md) for startup, config, sentinel and license, and [commands.md](../commands.md) for the commands.

Download **`rcc-linux-binaries-v0.1.0.tar.xz`** and extract it here — `tar xf rcc-linux-binaries-v0.1.0.tar.xz` — for the `rcc-server`, `rcc-utility` and `client-test` binaries and their license files (executable bits preserved). Verify the download with `sha256sum -c rcc-linux-binaries-v0.1.0.tar.xz.sha256`.

## Benchmarks

rcc vs Dragonfly across server sizes (c6in instances, 8 → 48 vCPU), memtier_benchmark. rcc leads **pipelined GET at every size** — roughly 1.6–1.8× ahead of Dragonfly v2.0.2 (at 48 vCPU, 14.0 vs 9.0 M ops/s). On single-command it leads up to 32 vCPU, where Dragonfly draws level and edges ahead at 48.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="benchmarks/scaling-pipelined-dark.svg">
  <img alt="Pipelined GET throughput by server vCPU, rcc vs Dragonfly: rcc 3.3/6.5/10.9/14.0 vs Dragonfly 2.1/3.6/6.5/9.0 million ops/sec at 8/16/32/48 vCPU" src="benchmarks/scaling-pipelined-light.svg" width="640">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="benchmarks/scaling-single-dark.svg">
  <img alt="Single-command GET throughput by server vCPU, rcc vs Dragonfly, million ops/sec" src="benchmarks/scaling-single-light.svg" width="640">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="benchmarks/scaling-single-set-dark.svg">
  <img alt="Single-command SET throughput by server vCPU, rcc vs Dragonfly, million ops/sec" src="benchmarks/scaling-single-set-light.svg" width="640">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="benchmarks/scaling-latency-dark.svg">
  <img alt="Pipelined GET average latency by server vCPU, rcc vs Dragonfly, milliseconds" src="benchmarks/scaling-latency-light.svg" width="640">
</picture>

| Metric | Engine | 8 vCPU | 16 vCPU | 32 vCPU | 48 vCPU |
|---|---|--:|--:|--:|--:|
| Pipelined GET (M ops/s) | **rcc** | 3.3 | 6.5 | 10.9 | 14.0 |
| | Dragonfly | 2.1 | 3.6 | 6.5 | 9.0 |
| Single-command GET (M ops/s) | **rcc** | 0.91 | 1.89 | 3.50 | 3.92 |
| | Dragonfly | 0.76 | 1.71 | 3.03 | 4.33 |
| Single-command SET (M ops/s) | **rcc** | 0.88 | 1.84 | 3.25 | 3.82 |
| | Dragonfly | 0.72 | 1.55 | 3.00 | 4.11 |

Pipelined GET latency (ms, lower is better):

| vCPU | Engine | avg | p50 | p99 | p99.9 |
|--:|---|--:|--:|--:|--:|
| 8 | **rcc** | 0.93 | 0.89 | 1.66 | 1.97 |
| 8 | Dragonfly | 1.43 | 1.37 | 2.37 | 2.81 |
| 16 | **rcc** | 0.46 | 0.45 | 1.04 | 1.26 |
| 16 | Dragonfly | 0.72 | 0.64 | 1.57 | 2.81 |
| 32 | **rcc** | 0.29 | 0.24 | 0.75 | 0.97 |
| 32 | Dragonfly | 0.42 | 0.35 | 1.02 | 1.66 |
| 48 | **rcc** | 0.21 | 0.17 | 0.67 | 0.82 |
| 48 | Dragonfly | 0.34 | 0.28 | 0.83 | 1.41 |

Server c6in.{2,4,8,12}xlarge (8/16/32/48 vCPU), client c6in.16xlarge (64 vCPU), all on Amazon Linux 2023 (AWS); rcc-server v0.1.0, Dragonfly v2.0.2. Each cell is the average of that size's runs. Higher is better for throughput, lower for latency.

```bash
# single-command SET (ratio 1:0) and GET (ratio 0:1)
memtier_benchmark -s <server> --ratio 1:0 -t 60 -c 20 -n 200000   --distinct-client-seed --hide-histogram
memtier_benchmark -s <server> --ratio 0:1 -t 60 -c 20 -n 200000   --distinct-client-seed --hide-histogram

# pipelined GET, 10-deep pipeline
memtier_benchmark -s <server> --ratio 0:1 -t 60 -c 5  -n 2000000 --pipeline=10 --distinct-client-seed --hide-histogram
```

<sub>Benchmarks are our own measurements on the setup described; they depend on hardware, config and workload and are not vendor-published results. Dragonfly is a trademark of DragonflyDB Ltd., used here only to identify the software compared; rcc-server is not affiliated with or endorsed by it.</sub>

## Contents

| File | What it is |
|---|---|
| `rcc-linux-binaries-v0.1.0.tar.xz` (+ `.sha256`) | `rcc-server`, `rcc-utility`, `client-test` binaries + `LICENSE-BINARY` and each binary's `*-THIRD-PARTY-LICENSES.md` |
| `benchmarks/` | benchmark charts |
| `scripts/` | start/stop small local clusters |

## Scripts

`scripts/` start small local clusters (run from this folder after extracting `rcc-linux-binaries-v0.1.0.tar.xz` here, so the binaries sit alongside):

```bash
./scripts/start_1m2r.sh     # 1 master + 2 replicas
./scripts/stop_nodes.sh     # stop them (add `clean` to delete their folders)
```
