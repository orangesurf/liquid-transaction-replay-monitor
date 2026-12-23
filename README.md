# Liquid 2026-09-06 incident: fork transaction replay sets

On 2026-09-06 an Elements range-proof verification-**cache** bug (commit `c26d719`,
which bound the cache key to asset + scriptPubKey but concatenated the fields with no
length separators) was exploited to mint L-BTC on Liquid mainnet. The chain split at
height **4,050,335**: most nodes rejected the exploit block **4,050,336** and stalled,
while a minority built an 897-block fork to **4,051,232**.

This repo lists every transaction on that abandoned fork so anyone can watch which ones
reappear ("are replayed") once the valid chain restarts, and independently reproduce the
fork to confirm these transactions exist only on the invalid chain.

- Halt / last common block: **4,050,335** `aad24e4fb64ca8adf4961667da87820cd48e553957ac64e75de7cdb298b5d66b`
- Exploit (mint) block: **4,050,336** `e1d9a2aae69e0fc3ca18f7f7f84e0615e92a5e3b5000d66c10c34043346da0d5`
- Mint tx: `f24a4b179b5cc7e88b25a763911f7cbdf2bf45d1d1b5ab611e94461cef0a183f`

<!-- MONITOR:START -->
## Live status — auto-updated

**Valid chain tip:** 4,200,385 · **150,050 block(s) past the halt** (4,050,335)  
**Replayed:** 608 / 608 expected · 0 / 8 tainted  
_Last change: 2026-12-23T02:28:29Z · source: mempool's liquid.network · updated hourly, committed on change._

```mermaid
xychart-beta
    title "Fork transactions replayed on the valid chain"
    x-axis ["12-09T00:52", "12-09T12:53", "12-10T04:21", "12-10T19:52", "12-11T10:27", "12-12T04:24", "12-12T19:56", "12-13T08:44", "12-14T01:06", "12-14T15:47", "12-15T12:54", "12-16T06:45", "12-16T18:06", "12-17T00:11", "12-17T05:59", "12-17T13:17", "12-17T18:31", "12-17T22:52", "12-18T02:25", "12-18T09:43", "12-18T16:20", "12-18T20:39", "12-19T00:34", "12-19T06:23", "12-19T12:36", "12-19T17:43", "12-19T21:25", "12-20T01:03", "12-20T06:28", "12-20T13:26", "12-20T18:29", "12-20T22:29", "12-21T02:13", "12-21T09:02", "12-21T19:08", "12-22T01:33", "12-22T09:01", "12-22T16:54", "12-23T00:41", "12-23T02:28"]
    y-axis "replayed" 0 --> 608
    line [608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608, 608]
```

```mermaid
xychart-beta
    title "Valid chain blocks past the halt"
    x-axis ["12-09T00:52", "12-09T12:53", "12-10T04:21", "12-10T19:52", "12-11T10:27", "12-12T04:24", "12-12T19:56", "12-13T08:44", "12-14T01:06", "12-14T15:47", "12-15T12:54", "12-16T06:45", "12-16T18:06", "12-17T00:11", "12-17T05:59", "12-17T13:17", "12-17T18:31", "12-17T22:52", "12-18T02:25", "12-18T09:43", "12-18T16:20", "12-18T20:39", "12-19T00:34", "12-19T06:23", "12-19T12:36", "12-19T17:43", "12-19T21:25", "12-20T01:03", "12-20T06:28", "12-20T13:26", "12-20T18:29", "12-20T22:29", "12-21T02:13", "12-21T09:02", "12-21T19:08", "12-22T01:33", "12-22T09:01", "12-22T16:54", "12-23T00:41", "12-23T02:28"]
    y-axis "blocks" 0 --> 150050
    line [129791, 130515, 131437, 132370, 133243, 134320, 135252, 136022, 137003, 137887, 139147, 140220, 140903, 141274, 141621, 142057, 142373, 142634, 142847, 143286, 143681, 143942, 144177, 144522, 144896, 145204, 145428, 145646, 145970, 146389, 146692, 146932, 147156, 147564, 148167, 148553, 149003, 149475, 149786, 150050]
```

### Recent changes

| UTC | valid tip | grown | replayed (exp / tainted) | on fork |
|---|---|---|---|---|
| 2026-12-23T02:28:29Z | 4,200,385 | 150,050 | 608 | False |
| 2026-12-23T00:41:40Z | 4,200,121 | 149,786 | 608 | False |
| 2026-12-22T16:54:42Z | 4,199,810 | 149,475 | 608 | False |
| 2026-12-22T09:01:08Z | 4,199,338 | 149,003 | 608 | False |
| 2026-12-22T01:33:04Z | 4,198,888 | 148,553 | 608 | False |
| 2026-12-21T19:08:14Z | 4,198,502 | 148,167 | 608 | False |
| 2026-12-21T09:02:42Z | 4,197,899 | 147,564 | 608 | False |
| 2026-12-21T02:13:28Z | 4,197,491 | 147,156 | 608 | False |
| 2026-12-20T22:29:38Z | 4,197,267 | 146,932 | 608 | False |
| 2026-12-20T18:29:32Z | 4,197,027 | 146,692 | 608 | False |
| 2026-12-20T13:26:45Z | 4,196,724 | 146,389 | 608 | False |
| 2026-12-20T06:28:44Z | 4,196,305 | 145,970 | 608 | False |
| 2026-12-20T01:03:27Z | 4,195,981 | 145,646 | 608 | False |
| 2026-12-19T21:25:31Z | 4,195,763 | 145,428 | 608 | False |
| 2026-12-19T17:43:02Z | 4,195,539 | 145,204 | 608 | False |
<!-- MONITOR:END -->

## Contents

- **`expected-replay/<txid>.hex`** — 608 legitimate transactions from the fork, one full
  raw transaction per file (hex, including witness). We **expect** most of these to be
  re-mined on the valid chain during recovery. Rebroadcastable with `sendrawtransaction`.
- **`do-not-expect-replay/<txid>.hex`** — the 8 tainted transactions: the mint and its
  spend-descendants. These move inflated L-BTC that does not exist on the valid chain, so
  they can **never** be replayed. If any appears on the valid chain, the inflation was
  accepted there.
- **`coinbase/<txid>.hex`** — the 897 per-block coinbase (fee-collection) transactions,
  one per fork block. Archived for completeness; these are not replay candidates, since
  every block mints its own coinbase.
- **`blocks/<height>-<hash>.bin`** — the raw serialized blocks: the 897 fork blocks
  (4,050,336–4,051,232) plus the valid anchor block 4,050,335. This is the primary source;
  the raw transactions above are sliced from these. Feed them to a node with `submitblock`.
- `blocks.csv` — manifest of every block file: `height,hash,time_iso,tx_count,size_bytes,sha256,chain`
  (`chain` is `fork` or `valid-anchor`). Use the sha256 column to verify integrity.
- `expected-replay.csv`, `do-not-expect-replay.csv`, `replay-sets.json` — the same tx sets
  as txid lists with fork heights (and roles for the tainted set).

Match is by **exact txid** appearing on the valid chain **above height 4,050,335**.

## Counts
| set | count |
|---|---|
| expected to replay | 608 |
| never replayable (tainted) | 8 |
| coinbase (excluded — each valid block has its own) | 897 |

## Independently reproduce the affected chain

This is the approach verified to work. **Research / archival only:** a node that does this
lands on the invalid fork and will not rejoin the real chain on its own (see the last note).

1. Build and run Elements at a commit that includes the vulnerable cache-key commit
   `c26d719` — e.g. master `c7e856fab1b0c4d37005e25c0940184d812a26a0` (reports
   `v28.99.0-c7e856fab1b0`). Sync `liquidv1` to the halt tip 4,050,335. Run it **isolated**
   (`-connect=0 -listen=0`) so it neither adopts a competing honest chain nor propagates
   the invalid fork.

2. Poison the range-proof cache by pushing block 4,050,335's primer transactions back
   through the mempool (the only path that inserts into the cache):

       elements-cli invalidateblock aad24e4fb64ca8adf4961667da87820cd48e553957ac64e75de7cdb298b5d66b

   This rewinds to 4,050,334 and re-admits 4,050,335's transactions to the mempool.

3. Reconnect:

       elements-cli reconsiderblock aad24e4fb64ca8adf4961667da87820cd48e553957ac64e75de7cdb298b5d66b

   Block 4,050,336's mint output now computes the same cache key as a primer output,
   hits the poisoned entry, skips `secp256k1_rangeproof_verify`, and is accepted. The node
   reorgs onto the fork.

4. On an isolated node (no peers to serve block bodies), feed the fork forward yourself.
   The raw blocks are large; the raw transactions in this repo are also enough to rebuild
   the tainted history. If you have the block bodies, `submitblock` heights
   4,050,337 … 4,051,232 in order, and start with `-validatepegin=0` (peg-in mainchain
   re-checks otherwise block forward progress; this does not change the resulting
   chainstate).

**Why this proves the point:** the *same binary* on a cold cache (an ordinary from-disk
sync) rejects 4,050,336 with `mandatory-script-verify-flag-failed, Range proof verification
failed`. Acceptance requires the poisoned cache entry, which only mempool acceptance
(store=true) inserts; block connection never does. So these transactions live only on an
invalid chain, and the `do-not-expect-replay/` set can never be valid on the real chain.

**Getting back:** once on the fork (tip 4,051,232, the most-work chain) a node will not
switch back automatically. To rejoin, `invalidateblock 4050336` to drop to 4,050,335, or
reindex — and even then only once a restarted honest chain out-works the fork.

## Automated monitor (GitHub Action)

`.github/workflows/monitor.yml` runs `monitor/check.py` hourly against mempool's
liquid.network Esplora and records the valid chain's state:

- `monitor/status.json` — current tip height/hash, blocks grown past the halt, how many
  of each set have been replayed, and two alert flags: `fork_adopted_ALERT` (liquid.network
  reorged onto the fork) and `tainted_replayed_ALERT` (an inflated tx appeared on the valid
  chain — should never happen).
- `monitor/tips-history.csv` — one row each time the state changes.

It only queries liquid.network (mempool's instance), does the expensive per-block replay
scan only once the chain advances past 4,050,335 on a non-fork chain, and commits back only
on change, so history stays clean. Enable Actions on the repo and allow workflow write
access (Settings → Actions → General → Workflow permissions → Read and write). Scheduled
runs are best-effort and GitHub pauses schedules after 60 days without a commit.

## Monitor for replay

For each `<txid>.hex`, the filename is the txid. Against a node with `-txindex` on the
valid chain:

    elements-cli getrawtransaction <txid> true

Treat it as replayed if it returns and its confirming block height is **> 4,050,335**. Or
scan valid blocks above the halt height and match txids. To help a transaction along, the
raw hex is provided: `elements-cli sendrawtransaction "$(cat expected-replay/<txid>.hex)"`.

## Caveats

- Exact-txid only: a transaction re-signed with a different fee gets a new txid and will
  not match, even if economically equivalent.
- "Expected" is not a guarantee: a user may never rebroadcast, or a conflict may prevent
  re-mining. The list is what to watch, not a prediction each will appear.
- Fork data source: an Esplora raw-block archive of heights 4,050,336–4,051,232; each raw
  transaction was sliced from its block and its txid round-trip verified.
