# Commands

Commands supported by rcc-server. Replies follow RESP2 and RESP3 

## Connection

| Command | Notes |
|---|---|
| `AUTH [user] password` | |
| `HELLO [2\|3] [AUTH user pass] [SETNAME name]` | switch RESP2 / RESP3 |
| `PING [msg]`, `ECHO msg` | |
| `SELECT index` | only `0`, one database |
| `CLIENT SETNAME \| GETNAME \| ID \| SETINFO \| INFO` | |
| `COMMAND [COUNT \| LIST \| INFO \| GETKEYS \| DOCS]` | `DOCS` replies empty |
| `RESET`, `QUIT` | |

## Keyspace

| Command | Notes |
|---|---|
| `DEL key [key ...]`, `EXISTS key [key ...]` | |
| `TYPE key` | `string`, `list`, `hash`, `set`, `zset`, `JSON`, `bloomfilter`, `ratelimiter`, `none` |
| `EXPIRE`, `PEXPIRE`, `EXPIREAT`, `PEXPIREAT` | |
| `TTL key`, `PTTL key` | |
| `SCAN cursor [MATCH pattern] [COUNT n] [TYPE type]` | across all shards |
| `DBSIZE` | counts expired(expired keys removed on GET or on segment splits) |
| `DUMP key`, `RESTORE key ttl payload [REPLACE] [ABSTTL] FORMAT CUSTOM` | payload is rcc's own format, `FORMAT CUSTOM` required |
| `FLUSHALL` | |

## String

| Command | Notes |
|---|---|
| `SET key value [NX \| XX] [GET] [EX s \| PX ms \| EXAT ts \| PXAT ts \| KEEPTTL]` | |
| `GET key` | |
| `SETNX key value` | 1 set, 0 key existed |
| `SETEX key seconds value`, `PSETEX key ms value` | |
| `GETDEL key` | |
| `GETEX key [EX s \| PX ms \| EXAT ts \| PXAT ts \| PERSIST]` | |
| `MGET key [key ...]` | non-string keys are nil |
| `MSET key value [key value ...]` | keys locked together |
| `APPEND key value`, `STRLEN key` | |
| `INCR`, `DECR`, `INCRBY`, `DECRBY`, `INCRBYFLOAT` | |

Not yet: `MSETNX`, `GETSET`, `GETRANGE`/`SUBSTR`, `SETRANGE`, `LCS`, `SET ... IFEQ`.

## Hash

`HSET`, `HMSET`, `HSETNX`, `HGET`, `HMGET`, `HGETALL`, `HKEYS`, `HVALS`, `HLEN`, `HSTRLEN`, `HEXISTS`, `HDEL`,
`HINCRBY`, `HINCRBYFLOAT`, `HRANDFIELD`, `HSCAN`

## List

`LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LRANGE`, `LINDEX`, `LSET`, `LLEN`, `LREM`, `LTRIM`

## Set

`SADD`, `SREM`, `SPOP`, `SRANDMEMBER`, `SCARD`, `SISMEMBER`, `SMISMEMBER`, `SMEMBERS`, `SSCAN`

Not yet: `SUNION`, `SINTER`, `SDIFF`, `SMOVE` and their `*STORE` forms.

## Sorted set

| Group | Commands |
|---|---|
| write | `ZADD`, `ZINCRBY`, `ZREM`, `ZREMRANGEBYRANK`, `ZREMRANGEBYSCORE`, `ZREMRANGEBYLEX` |
| pop | `ZPOPMIN`, `ZPOPMAX`, `ZMPOP` |
| read | `ZCARD`, `ZSCORE`, `ZMSCORE`, `ZRANK`, `ZREVRANK`, `ZCOUNT`, `ZLEXCOUNT`, `ZRANDMEMBER`, `ZSCAN` |
| range | `ZRANGE`, `ZRANGEBYSCORE`, `ZRANGEBYLEX`, `ZREVRANGE`, `ZREVRANGEBYSCORE`, `ZREVRANGEBYLEX`, `ZRANGESTORE` |
| multi-key | `ZUNION`, `ZINTER`, `ZDIFF`, `ZINTERCARD`, `ZUNIONSTORE`, `ZINTERSTORE`, `ZDIFFSTORE` |

## JSON

`JSON.SET`, `JSON.GET`, `JSON.MGET`, `JSON.MSET`, `JSON.MERGE`, `JSON.DEL`, `JSON.FORGET`, `JSON.CLEAR`, `JSON.TYPE`,
`JSON.TOGGLE`, `JSON.NUMINCRBY`, `JSON.NUMMULTBY`, `JSON.STRAPPEND`, `JSON.STRLEN`,
`JSON.ARRAPPEND`, `JSON.ARRINSERT`, `JSON.ARRINDEX`, `JSON.ARRLEN`, `JSON.ARRPOP`, `JSON.ARRTRIM`,
`JSON.OBJKEYS`, `JSON.OBJLEN`, `JSON.RESP`, `JSON.DEBUG`

JSONPath (`$...`) and legacy paths (`.a.b`) both work. `JSON.MSET` is atomic.

## Bloom filter

`BF.RESERVE`, `BF.ADD`, `BF.MADD`, `BF.INSERT`, `BF.EXISTS`, `BF.MEXISTS`, `BF.CARD`, `BF.INFO`

## Rate limiter

| Command | Notes |
|---|---|
| `CL.THROTTLE key max_burst count period [quantity]` | GCRA limiter |

## Server

| Command | Notes |
|---|---|
| `INFO [section ...]` | server, clients, memory, persistence, stats, replication, cluster, keyspace |
| `CONFIG GET pattern [pattern ...]` | read-only view of the startup settings |
| `CONFIG SET name value` | always refused, settings are fixed at startup |
| `CONFIG RESETSTAT` | resets the connection counter only |
| `BGSAVE` | snapshot now |
| `ROLE` | `master` / `slave` (on the sentinel port: `sentinel`) |

## Cluster

| Command | Notes |
|---|---|
| `CLUSTER SLOTS`, `CLUSTER SHARDS`, `CLUSTER NODES` | |
| `CLUSTER MYID`, `CLUSTER INFO`, `CLUSTER KEYSLOT key` | |
| `CLUSTER SLOTSJSON` | slot table as JSON (used by `rcc-utility op=slots_json`) |
| `READONLY`, `READWRITE` | always OK, replicas serve reads either way |
| `REPLICAOF host port` | make this node a replica (`rcc-utility op=repl_of` sends it) |

Cluster changes (join, replicas, takeover) go through `rcc-utility`, see the main [README](https://github.com/remoteclustercache/rcc-utility).

## Sentinel

On the sentinel port (data port + 20000), and on the data port too:

`SENTINEL MASTERS | MASTER | GET-MASTER-ADDR-BY-NAME | REPLICAS | SENTINELS | MYID | CKQUORUM | MONITOR | REMOVE | RESET | HELP`
(`PRIMARY`/`PRIMARIES`/`GET-PRIMARY-ADDR-BY-NAME`/`SLAVES` aliases too)

The sentinel port takes only `SENTINEL`, `ROLE`, `INFO`, `PING`, `HELLO`, `AUTH`, `CLIENT`, `COMMAND`, `QUIT`, `RESET`.

## Not supported

`KEYS`, `RENAME`,
transactions (`MULTI`/`EXEC`), scripting (`EVAL`), pub/sub, streams, blocking list commands.
