# Coalesce Releases

Prebuilt binaries for the Coalesce node. Source code is not published here.

Coalesce is a **multi-party payment channel**: a group shares one on-chain Bitcoin
UTXO (a "hyperedge") and pays each other off-chain, settling to the blockchain only
on open/close. There is no server and no coordinator — every node holds only its own
key share and wallet.

## Install

```bash
curl -sSL https://raw.githubusercontent.com/ayushn2/coalesce-releases/main/install.sh | bash
```

Detects your OS/arch and installs `coalesce-node` — **never with sudo**. It
picks a directory that is already on your PATH and writable by your user
(e.g. Homebrew's bin dir), so on most machines there's nothing else to do;
only if no such directory exists does it fall back to `~/.local/bin` and
print the one-line PATH addition. Pick the location yourself with
`COALESCE_INSTALL_DIR=<dir>`.

Windows: v0.1.20 and later publish no Windows binary, because the node lock needs `flock`. Use WSL2 with the Linux install above. The last Windows `.exe` is in v0.1.19 on the [Releases](https://github.com/ayushn2/coalesce-releases/releases) page; don't mix it with v0.1.20 members.

macOS/Linux users can instead install via Homebrew:

```bash
brew install ayushn2/tap/coalesce
```

### If `coalesce-node` is not found

On some Linux systems — fresh Ubuntu EC2 instances especially — none of
the usual writable-and-already-on-PATH directories exist yet, so the
installer falls back to `~/.local/bin`. That directory often isn't on
PATH by default there. **The installation still succeeded**; running
`coalesce-node --version` right after just can't find it yet.

The installer already prints a note when this happens. If you missed it
or are checking after the fact, add `~/.local/bin` to your PATH:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

(use `~/.zshrc` instead if your shell is zsh)

## Prerequisite: you need a live signet Bitcoin node

Coalesce runs on Bitcoin **signet** (free test coins, not mainnet). For any real
use — funding, sending, closing a channel — your machine needs its own **running**
`bitcoind -signet` instance; Coalesce does not include or manage this for you.

```bash
# Install Bitcoin Core from https://bitcoincore.org/en/download, then:
bitcoind -signet -daemon

bitcoin-cli -signet createwallet mywallet
bitcoin-cli -signet -rpcwallet=mywallet getnewaddress
# Fund the address from a signet faucet (search "bitcoin signet faucet")
```

Coalesce authenticates to your node automatically via its cookie file — no RPC
username/password needed for a default `bitcoind -signet` setup.

> You can try Coalesce **without** any Bitcoin node using the local demo below —
> it uses simulated balances. A live signet node is only required once you want to
> move real signet BTC.

## Quick local demo (no Bitcoin needed)

Runs a 3-member hyperedge on one machine with pretend balances:

```bash
coalesce-node init -dir ./demo -nodes 3 -base-port 9000 -balance 100000000

# in 3 separate terminals:
coalesce-node run -config ./demo/node0.json
coalesce-node run -config ./demo/node1.json
coalesce-node run -config ./demo/node2.json
```

At any node's prompt: `bal`, `send node1 5000`, `propose`, `bal`, `quit`.

## Networking

NAT traversal is automatic — no flags, no relay/STUN server to run. If a
direct connection to a peer isn't reachable, your node falls back to
hole-punching or relaying through a peer you're already connected to on
its own. For best connectivity, forward your advertised `-addr host:port`
for **both TCP and UDP** (UDP carries the hole-punch signaling; TCP
carries the actual connection).

**Set `COALESCE_RELAY_PORT`.** Without it, the relay listener binds a
random port every time your node starts — a moving target you can't open
in advance on a firewall. Pinning it to a fixed port lets you open exactly
that one port, once, and forget about it. Any node may end up relaying
traffic for another member stuck behind a NAT it can't otherwise escape,
so open this port even if you don't think you personally need relaying.

### Local machine vs. a cloud VM (EC2, Azure, GCP, ...)

A home router's default is usually "allow outbound, figure out inbound via
NAT" — which is exactly what the automatic hole-punch/relay fallback
above is for. A cloud VM's default is the opposite: **its firewall
(AWS Security Group, Azure NSG, GCP firewall rule, ...) blocks all inbound
traffic until you explicitly allow it.** If peers can't reach your cloud
node, check the firewall before anything else.

- **Use the VM's public IP/DNS name for `-addr`, never its private one.**
  Cloud VMs usually have both; only the public address is reachable by
  other members over the internet.
- **Open two ports, both for TCP and UDP:** the port in your `-addr`, and
  your `COALESCE_RELAY_PORT`. A cloud VM is usually reachable enough that
  it rarely needs hole-punch/relay for its own inbound connections — but
  peers behind home NATs may still need it as their relay, so both ports
  need to be open regardless.

## Real use on signet

```text
   codes + form cluster   →   group key   →   put money in   →   transact   →   take money out
   (identity, bootstrap)        (keygen)        (dfund)            (send)         (coopclose)
```

1. **Get a signet node + funded wallet** — see prerequisite above.
2. **Make your member code with `identity`, and share it.** Each member runs
   `identity` once. It prints one public line, your member code. Send that line
   to the other members over a channel you trust (chat, phone):

   ```bash
   coalesce-node identity -dir ./me -addr 1.2.3.4:9000
   # Your member code: 1.2.3.4:9000@8845-a836-0c08-1a4b-d41e-2502-cd11-dad5
   ```
3. **Form the cluster with `bootstrap`.** Everyone runs one command with the
   SAME list of member-code lines (v0.1.22+). It exchanges public identity
   bundles over authenticated connections, with no private key crossing the
   wire and no manual file copying, then continues straight into running your
   node, with no separate `run` step. Everyone has 20 minutes to start
   (`-wait` changes it), and nobody has to go first:

   ```bash
   export COALESCE_BTC_NET=signet
   export COALESCE_BTC_HOST=localhost:38332

   coalesce-node bootstrap -dir ./me -addr 1.2.3.4:9000 \
     -peers "1.2.3.4:9000@8845-…,5.6.7.8:9001@cff3-…,9.10.11.12:9002@1257-…" \
     -wallet mywallet -enforce
   ```

   The coordinator refuses anyone whose key doesn't match their code. Every
   member refuses a member list that doesn't match its own list and writes
   nothing. Before `keygen`, compare the printed member codes with the others.
   Plain addresses without codes are refused unless you add
   `-skip-member-codes` (testing only: impostors could join).

   `-enforce` (self-protection, recommended) is safe to pass now — it
   activates automatically once the cluster is funded. Forgot `-wallet`? Type
   `attach-wallet <name>` at the prompt later — no restart needed.
4. **Generate the group key** — once everyone is running, any member types
   `keygen`. Dealerless: no machine ever holds the full key. Each node
   restarts itself automatically to load its share.
5. **Fund the channel** — every member independently types `dfund <sats>` with
   whatever amount THEY want to commit (any value up to their wallet balance).
   Your payout destination defaults to this same wallet; override with
   `dfund <sats> [fee] <address>`. Once every member has run `dfund`, each
   node restarts automatically into the funded channel.
6. **Transact** — `bal`, `send <peer> <sats>`. Checkpoints finalize
   automatically (`propose` forces one early).
7. **Take money out** — any member types `coopclose`. Everyone co-signs one
   closing transaction; the full settlement prints before broadcasting, and
   your node reports your final payout once it confirms. The cluster is then
   permanently closed — `bal` shows the final on-chain payouts, further
   sends/closes are refused, and this survives restarts.
   If the other members won't co-sign, `forceclose confirm` exits on your own
   (v0.1.20+; see the command reference).

### Other ways to form a cluster

| Method | When | Trade-off |
|---|---|---|
| `bootstrap -discover -want <n> [-room <name>]` | You don't know the other members — find strangers via public Nostr relays | Every member is held to its signed announcement (v0.1.22+); proves key ownership, not real-world identity |
| `identity` + `assemble` | You want to inspect every bundle yourself, or you're air-gapped | Manual file passing; same no-shared-private-keys property |
| `init -distributed -hosts ...` | One trusted operator sets up everyone (demos) | That machine transiently holds every member's identity key |

These produce config files only — start your node afterward with
`coalesce-node run -config nodeI.json -wallet mywallet -enforce`. See
`coalesce-node <cmd> -h` for flags.

### What to expect at the prompt

The prompt narrates everything in plain wording ("cluster", not protocol
jargon), so these are the only behaviors worth knowing in advance:

- **Ceremonies tolerate stragglers.** `keygen` and `dfund` re-announce for a
  while, so a briefly-disconnected peer catches up — don't retype commands.
  If `keygen` makes no progress for a couple of minutes, Ctrl-C every node
  and retry.
- **`dfund` may put one prep transaction on-chain first** (to make a coin of
  your exact amount), bidding your node's live fee estimate; it warns every
  10 minutes if confirmation is slow.
- **Nothing runs on placeholder numbers.** Before funding completes,
  `send`/`propose`/`coopclose` refuse; over-balance sends are refused with
  exact figures; payments show as pending until a checkpoint confirms them (see `txs`,
  `balances`); a proposer can never confirm anything by itself.
- **Startup always re-checks whether the cluster is still open on-chain** —
  even if you were offline when it closed. If it finds a recognized
  cooperative close, it reports the final settled payouts itself and `bal`
  shows those. If it finds a spend it can't recognize, it prints a WARNING
  and refuses `send`/`propose`/`coopclose` until that's resolved, rather
  than risk acting on stale balances. Since v0.1.20 this also happens while
  running: any non-cooperative spend of the funding output (for example
  another member's `forceclose`) freezes the node.
- **One process per node (v0.1.20+).** A second `run`, or another command
  that writes the same node's files, exits with a lock error while the node
  is running. Stop the running node first.
- **`-enforce` runs on exactly one hyperedge (v0.1.20+).** A config listing
  more than one hyperedge is refused with `-enforce`, and by `fund`/`dfund`.
  Hyperedge names must be 1–64 characters from `A–Z a–z 0–9 _ -`.
- **Quorum must be a supermajority (v0.1.20+).** `bootstrap` and `assemble`
  refuse a `-quorum` that is not more than two-thirds of the members (for
  example 2-of-3). The default is always valid.

## Command reference

**CLI subcommands** (`coalesce-node <cmd> -h` for flags):

| Command | What it does |
|---|---|
| `bootstrap` | Set up a cluster over the network and continue straight into running it, with no manual file passing and no separate `run` step. `-dir <dir>`; `-addr <host:port>`; `-peers <addr@code,...>` (every member's line from `identity`, v0.1.22+; plain addresses need `-skip-member-codes`) or `-discover -want <n> [-room <name>]` (find strangers via public Nostr relays); `-wait <duration>` (how long everyone has to start; default 20m, at most 24h; v0.1.22+); `-quorum <N>`; `-balance <sats>`; `-wallet`/`-enforce`/`-verbose`/`-auto-root-depth`/`-auto-root-fallback` (same as `run`, carried straight through). The coordinator refuses members whose key doesn't match their code, and every member refuses a member list that doesn't match its own. Recommended for real, multi-operator setups. |
| `identity` | Generate your own identity key locally and print your member code line (`addr@code`) to share before `bootstrap` (v0.1.22+). Running it again in the same folder prints the same line. `-dir <dir>`; `-addr <host:port>` (your advertised address). Also pairs with `assemble` for manual setups. |
| `assemble` | Assemble a cluster from public identity bundles produced by `identity`. `-dir <dir>`; `-bundles <b0.json,b1.json,...>`; `-quorum <N>` (default: supermajority); `-balance <sats>`. No private key material is ever read or written. |
| `init` | Generate cluster configs in one step. `-distributed` = shareless; `-hosts`; `-nodes`, `-base-port`, `-balance`. Quicker than `bootstrap`/`identity`+`assemble`, but the operator running it transiently holds every participant's identity private key. |
| `run` | Run a node. `-config <file>` (required); `-wallet <name>` (enables funding); `-enforce` (self-protection); `-auto-root-depth <N>` (override the automatic-checkpoint threshold; 0 disables it); `-auto-root-fallback <dur>` (override the fallback-proposer timing); `-verbose` (print internal protocol diagnostics). |
| `fund` / `close` | Coordinator-run funding/closing — one machine holds all wallets, for demos/testing only. Prefer `dfund`/`coopclose` for real use. |

**Prompt commands** inside `run`:

| Command | What it does |
|---|---|
| `keygen` | Generate the group key distributed-ly (shareless clusters). Auto-restarts the node when done. |
| `attach-wallet <name>` | Wire up a bitcoind wallet for `dfund`, live, if the node wasn't started with `-wallet`. No restart needed. |
| `dfund <amountSat> [fee] [address]` | Commit YOUR OWN contribution (any amount, in sat) from your own wallet; optionally choose your close payout destination. Auto-restarts once your deposit confirms. |
| `send <peer> <sats>` | Pay another member. Over-balance sends are refused upfront with exact committed/pending/available figures. |
| `propose` | Confirm pending payments now with a checkpoint. Usually not needed: a checkpoint happens automatically once enough payments are pending (2 × members, at least 4). |
| `bal` | Show every member's **confirmed** balance. Pending payments don't change these numbers (like unconfirmed Bitcoin transactions); since v0.1.21 a line underneath says how many are pending. On a closed cluster, shows the final payouts paid by the close transaction instead. |
| `balances` | **(v0.1.21+)** Your own balances from this node's view, like `bitcoin-cli getbalances`: confirmed, pending incoming, pending outgoing, available to send now, after pending confirm, and progress toward automatic confirmation. Shows `unavailable` with the reason when the cluster can't send or confirm right now. |
| `txs` | **(v0.1.21+)** Payments this node knows about, like `bitcoin-cli listtransactions`: time, direction, counterparty, amount, status (`pending` / `confirmed` / `expired (conditional)`). Confirmed history covers the time since the node started. |
| `coopclose [fee]` | Cooperatively close — pays each member out to their chosen settlement address, printing the full settlement before broadcasting. Refuses on an already-closed cluster. Since v0.1.20 a member refuses to co-sign a close whose fee exceeds `max(1000 sat, min(500 sat/vB × size, funding/20))`. |
| `forceclose confirm` | **Unilateral exit (v0.1.20+)** when the others won't cooperate. Needs a funded cluster run with `-enforce`. Syncs once, freezes this node, broadcasts your latest signed commitment (adding a fee bump from your wallet if one is attached), and claims your balance after the dispute delay. The other members are paid immediately and you pay the fees. Irreversible once broadcast. It resumes after a restart. Typing `forceclose` alone only prints this warning. |
| `cond <connector> <destClusterID> <receiver> <sats> <timeout>` | Pay someone in another cluster through one connector. Since v0.1.20, routes longer than one hop are refused, and a node will not act as an intermediate connector. |
| `watch <clusterID> <txid> <vout>` | Watch a funding output on-chain |
| `quit` | Shut down (Ctrl-C also works) |

**Environment variables:**

| Variable | Meaning |
|---|---|
| `COALESCE_BTC_NET` | `signet` (or `regtest`) |
| `COALESCE_BTC_HOST` | your bitcoind RPC host, e.g. `localhost:38332` |
| `COALESCE_BTC_COOKIE` | override the cookie path (default: the standard signet cookie) |
| `COALESCE_BTC_USER` / `COALESCE_BTC_PASS` | RPC user/pass (only if you don't use cookie auth) |
| `COALESCE_RELAY_PORT` | Pin the relay listener to a fixed port instead of a random one |

## Safety notes

- **Signet only, experimental.** Free test coins. Do not use mainnet BTC.
- The design goal is that funds are safe as long as **more than two-thirds** of members
  are honest (standard threshold assumption), and that a single honest node can recover
  its own money. **This is not yet a guarantee of the shipped software:** the project's
  own security review still lists unresolved Critical/High findings, so treat every
  version as experimental.
- Run with `-enforce` for real use so your node defends itself automatically.
- Keep your `nodeX.key` file private — it is your identity in the group.
- `bootstrap -discover` proves you're connecting to whoever holds a given
  keypair (via a signed challenge-response), not that they're a specific
  real-world person — the inherent limit of meeting any stranger over a
  network, not a lesser guarantee unique to this feature. `bootstrap`'s
  discovery publishes small signed ads to public Nostr relays; nothing
  sensitive is in them (address, pubkey, cluster size), but they are public.
- This distribution is binary-only: since the source isn't published yet, you are
  trusting that this binary matches its claimed behavior. Source will be made public
  in the future.
- **Migration note (v0.1.6+):** `dfund` now records a settlement destination for
  each member. A hyperedge funded with an older version has no destination on file,
  and `coopclose` will refuse to run rather than guess — you'll need to add a
  `settlement_pkscript` (hex-encoded scriptPubKey) to each peer entry in every
  member's config file before closing such a cluster.
- **Migration note (v0.1.18+): upgrade every member together, not one at a time.**
  This version changes what every member cryptographically signs when a checkpoint
  finalizes. If even one member of your hyperedge is still on an older version, it
  will never be able to agree on a signed checkpoint with members on this version —
  any round it's drawn into will simply stall (safely; no funds are ever at risk)
  until it also upgrades. Update everyone in the group to v0.1.18+ at the same time.
- **Migration note (v0.1.19+): upgrade every member together again.** This release
  changes revocation-committee sizing, checkpoint content limits and signing/lock
  rules, in addition to hardening persistence. Update every member of a hyperedge to
  v0.1.19 at the same time; a member left behind can stall rounds it is drawn into.
- **Plaintext secrets on disk (v0.1.19+).** Per-checkpoint revocation shares are saved
  unencrypted in `*.revshares.json` (mode 0600), and unreadable ones are kept as
  `.corrupt` copies that are never deleted automatically. Protect the node's state
  directory like you protect `nodeX.key`. Encrypting these files is not part of this
  release.
- **Resync obligation is persistent (v0.1.19+).** If a node refuses a checkpoint it
  cannot reproduce, it records that durably and will not transact until verified sync
  has adopted it. If it restarts while that is unresolved (or while its state file
  could not be written), it stays blocked until the group produces a live checkpoint,
  so the rest of the group must be online. There is deliberately no command to
  override it. Do not delete the `<state>.nrs-clean` / `.nrs-dirty` marker files next
  to the state file. State files carrying this obligation use schema version 3 and
  cannot be read by older binaries. The durability design assumes the file system
  honours rename and directory fsync and has only been tested with simulated
  failures, not real power loss.
- **Migration note (v0.1.20+): upgrade every member together, and do not downgrade.**
  This release changes protocol validation rules every member must agree on
  (cross-hyperedge proof binding, zero-`H_rev` rejection, conditional-payment field
  rules). Update every member of a hyperedge to v0.1.20 at the same time. Once
  v0.1.20 has run, do not go back to v0.1.19: it would silently drop the record of
  consumed cross-hyperedge proofs and ignore the new sender-tip and force-close files.
  A hyperedge that already settled cross-hyperedge payments comes up fenced for
  cross-hyperedge settlement after the upgrade; payments inside the hyperedge are not
  affected.
- **More plaintext secrets on disk (v0.1.20+).** `*.sendertip.json` holds the
  sender's chain secret unencrypted (mode 0600). Protect it like `*.revshares.json`.
- **Connectors can't self-protect (v0.1.20+).** `-enforce` covers exactly one
  hyperedge, so a node that connects two hyperedges cannot run `-enforce`.
- **`forceclose` is new (v0.1.20+).** It has been tested against a simulated Bitcoin
  node only, and pays basic fees with no package-relay (TRUC) support. Prefer
  `coopclose` whenever the group cooperates.
- **Windows (v0.1.20+):** no Windows binary is published from this release. The node
  lock needs `flock`, which Windows does not provide. Use macOS or Linux (including
  WSL2).
