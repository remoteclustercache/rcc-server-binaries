# rcc-server-binaries

Remote cluster cache server (RESP2/RESP3 compatible).
Multithreaded with shared state: any core can serve any key, so a hot key doesn't overload a single core.

Prebuilt binaries and their licenses. Pick your platform's folder:

- [linux/](linux/) — Linux (x86_64)

See [commands.md](commands.md) for the commands rcc-server supports.

## Flexibility

- Start with one standalone node.
- Switch to sentinel mode by adding replicas and naming the master group.
- Switch to cluster mode by joining more masters, which moves slots to them.
- Each switch happens live, with no downtime.
- In cluster mode, clients must be cluster-aware (follow `MOVED`). A direct or sentinel client gets `MOVED` for slots on other masters.

## Start up

```
rcc-server [key=value ...]
```

| Arg | Default | Meaning |
|---|---|---|
| `threads=int` | system cores | worker threads |
| `shards=int` | threads | number of shards |
| `cfg=string` | | config file path |
| `host=string` | local network IP (127.0.0.1 if none) | address other nodes and clients use for this node |
| `port=int` | 6379 | data port |
| `logs=string` | `logs` | log dir |
| `file-log=yes/no` | yes | file logs |
| `console-log=yes/no` | yes | console logs |
| `batch_requests=int` | 32 | requests batched per pipeline read |

- A node writes its data and `instance.conf` into `cache_dir` (the current dir unless a cfg file sets it), and its logs into `logs`, so run each node in its own dir.
- Each node also opens a sentinel port at data port + 20000 (6379 -> 26379).

```bash
mkdir node-6379
cd node-6379
rcc-server port=6379
```

### Config file (optional)

`cfg=<path>` loads a TOML file. Any key left out uses its default. `host`, `port` and `batch_requests` given on the command line override the file.

```toml
host = "192.168.31.70"
port = 6379
cache_dir = "/var/lib/rcc/node-6379"   # data, snapshots, instance.conf (default ".")
credentials_file = "credentials.json"  # inside cache_dir, see below
snapshot_interval = 60                 # minutes between snapshots
server_con_pool_size = 1               # node <-> node connections
batch_requests = 32
repl_backlog_max_bytes = 67108864      # 64 MB replication backlog
min_replicas_max_lag_secs = 0          # >0: refuse writes (NOREPLICAS) once no replica pinged for this long
stale_replica_timeout_secs = 600       # drop a stale replica not re-synced within this, 0 never
rand_max_negative_count = 1000000      # max |count| for negative SRANDMEMBER/HRANDFIELD/ZRANDMEMBER
```

```bash
rcc-server cfg=node-6379.toml
```

Credentials file (JSON). Without one, the cluster token is `rcc` and the client is `client`/`rcc`:

```json
{
  "cluster_access_token":"<admin_token>",
  "client":[
    {
      "access_id":"<user>",
      "access_token":"<password>"
    }
  ]
}
```

## Sentinel

- Every node answers the sentinel commands, so sentinel clients work without separate sentinel processes.
- Clients connect to the sentinel ports (data port + 20000). `ROLE` there answers `sentinel`, data commands are refused.
- Failover needs at least 3 nodes (a raft quorum).

Name a master group once, on any node. The name is stored in raft and follows promotions.

```bash
valkey-cli -p <sentinel_port> SENTINEL MONITOR <master_name> <master_ip> <master_port> <quorum>

valkey-cli -p 26379 SENTINEL MONITOR mymaster <ip> 6379 2
valkey-cli -p 26380 SENTINEL GET-MASTER-ADDR-BY-NAME mymaster
```

Supported: `MASTERS`, `MASTER`, `GET-MASTER-ADDR-BY-NAME`, `REPLICAS`, `SENTINELS`, `MYID`, `CKQUORUM`, `MONITOR`, `REMOVE`, `RESET` (and the `PRIMARY` aliases). Not yet: pub/sub (`+switch-master`), `SENTINEL FAILOVER`.

## License

- **rcc-server** is proprietary. The binary is free to use and redistribute under the terms in `LICENSE-BINARY`; ship `LICENSE-BINARY` and `rcc-server-THIRD-PARTY-LICENSES.md` with every copy.
- **rcc-utility** and **client-test** are MIT. Their source and `LICENSE` files are in their repositories:
  - https://github.com/remoteclustercache/rcc-utility
  - https://github.com/remoteclustercache/client-test

Each binary also includes open-source components listed in its `*-THIRD-PARTY-LICENSES.md`, under their own licenses.

## Trademarks

Redis is a registered trademark of Redis Ltd. Valkey is a trademark of the Linux Foundation. Dragonfly is a trademark of DragonflyDB Ltd. rcc-server is not affiliated with, endorsed by or sponsored by any of them. The names are used only to describe protocol and client compatibility, or to identify software compared in benchmarks.
