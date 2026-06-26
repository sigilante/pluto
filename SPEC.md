# Pluto: Specification

> *Not-Mars.* A NockApp-based personal computing node that speaks Urbit's language
> without being Urbit — participating in the Urbit network as a comet while running
> on a fundamentally different foundation anchored to Nockchain.

Status: Draft
Last Updated: 2026-06-26

---

## Table of Contents

1. [Vision](#1-vision)
2. [Positioning](#2-positioning)
3. [Architecture Overview](#3-architecture-overview)
4. [Identity](#4-identity)
5. [Runtime: NockApp](#5-runtime-nockapp)
6. [Kernel Structure](#6-kernel-structure)
7. [Mini-Gall Vane](#7-mini-gall-vane)
8. [Ames Driver](#8-ames-driver)
9. [Jael Driver](#9-jael-driver)
10. [Other Drivers and Vane Stubs](#10-other-drivers-and-vane-stubs)
11. [Standard Agents](#11-standard-agents)
12. [MCP Integration](#12-mcp-integration)
13. [Lightning Integration](#13-lightning-integration)
14. [Nockchain Integration](#14-nockchain-integration)
15. [Attestation Model](#15-attestation-model)
16. [Repository Layout](#16-repository-layout)
17. [Phased Roadmap](#17-phased-roadmap)
18. [Relationship to Urbit](#18-relationship-to-urbit)
19. [Relationship to Groundwire](#19-relationship-to-groundwire)

---

## 1. Vision

Pluto is a personal computing node:

- Runs a **Gall-compatible agent userspace** so that existing Urbit agents can be ported
  with minimal changes and new agents can target a familiar interface.
- **Participates in the Urbit network as a comet** — a self-signed identity that the
  Urbit network already understands — so Pluto nodes can poke and subscribe to real
  Urbit ships out of the box.
- Is **rooted in Nockchain** for identity, payments, and on-chain application state, not
  Ethereum/Azimuth.
- Runs on the **NockApp Rust runtime** — open, fast, no governance overhead.
- Is natively compatible with **Lightning** and **Bitcoin** via agents drawn from
  Groundwire's prior art (Volt, SPV wallet).
- Exposes all agents as **MCP tools**, making Pluto nodes first-class AI-agent backends.

The name is intentional. Urbit is Mars. Pluto is not Mars. It occupies a related
orbital neighborhood, speaks some of the same language, but is a different kind of
object entirely.

---

## 2. Positioning

### What Pluto Is Not

- Not a fork of Urbit or Vere.
- Not a replacement for Urbit. Pluto nodes are comets and will always be second-class
  citizens in some Urbit apps. That is acceptable.
- Not a blockchain node with an Urbit UI bolted on. The two are deeply integrated:
  Nockchain is the identity and payment layer; Urbit compatibility is the social and
  application layer.

### What Pluto Is

A sovereign personal server that:

| Capability | Mechanism |
|---|---|
| Runs multi-agent applications | Mini-Gall vane (Hoon) |
| Communicates with Urbit ships | Ames protocol (Rust driver) |
| Has a free cryptographic identity | Self-signed comet `@p` |
| Has an on-chain identity | Nockchain keypair + attestation |
| Transacts on Bitcoin/Lightning | `%lightning` agent |
| Transacts on Nockchain | `%wallet` agent |
| Is accessible to AI agents | MCP server driver |
| Persists state durably | NockApp PMA + event log |

### The Comet Strategy

Urbit comets are 128-bit self-signed ships. Their identity is literally the hash of their
public key — no Azimuth registration, no Ethereum, no purchase required. Other ships
accept comet keys via self-attestation in the Ames packet header. Galaxies relay
packets for comets. Most Urbit applications accept comets, some reject them; that is an
application-layer policy decision, not a protocol limitation.

Pluto adopts the comet identity wholesale. A Pluto node derives its `@p` from its
ed25519 public key using the same algorithm as Urbit comets. From the perspective of
any Urbit ship, a Pluto node is indistinguishable from a comet. This is not a hack —
comets are a first-class ship class in the Ames protocol, specifically designed for
self-signed participation.

---

## 3. Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│                   User Agents (Hoon)                     │
│       %hood   %wallet   %vault   %lightning   %graph     │
├──────────────────────────────────────────────────────────┤
│               Mini-Gall Vane (Hoon)                      │
│    yokes=(map term agent)  ·  bowl construction          │
│    dispatch  ·  sub tables  ·  mule error isolation      │
├────────────┬─────────────┬───────────────────────────────┤
│  %behn     │  %eyre      │  lull / zuse types            │
│  (timer    │  (HTTP      │  (Gall-compatible bowl,       │
│   stub)    │   stub)     │   agent, card, note, gift)    │
├────────────┴─────────────┴───────────────────────────────┤
│               NockApp Kernel (Nock/Hoon)                 │
│        compiled kernel jam  ·  wrapper.hoon fort         │
├──────────────────────────────────────────────────────────┤
│               NockApp Runtime (Rust)                     │
│       nockapp crate  ·  nockvm  ·  PMA  ·  event log    │
├──────┬────────┬────────┬──────────┬───────────┬──────────┤
│ Ames │  HTTP  │ Timer  │  Jael    │ Nockchain │ MCP/SSE  │
│(UDP) │(eyre)  │(behn)  │(Azimuth) │  (gRPC)   │(HTTP)    │
└──────┴────────┴────────┴──────────┴───────────┴──────────┘
  UDP    HTTP    tokio   Eth RPC     gRPC      HTTP/SSE
```

### Data Flow: Incoming Urbit Poke

```
UDP packet
  → pluto-ames: decode shot, verify/decrypt
  → pluto-ames: extract plea [agent-name path payload]
  → kernel poke: wire=[%ames src-@p agent-name ...] cause=payload
  → mini-Gall: route to agent by wire prefix
  → agent on-poke: [mark vase] → (quip card form)
  → mini-Gall: collect cards
  → effect broadcast: [%ames rcvr-@p boon payload] / [%eyre response]
  → pluto-ames: encode and send boon (ack/nack)
```

### Data Flow: Outgoing Agent Message

```
agent emits card: [%pass wire %agent [their-ship %their-app] [%poke mark vase]]
  → mini-Gall: resolve to %ames effect
  → effect: [%ames rcvr-@p plea agent-path payload]
  → pluto-ames driver: encode plea, encrypt, send UDP
  → remote ship: receives plea, sends boon ack
  → pluto-ames: decode boon, kernel poke [%ames rcvr-@p agent-name wire] [%poke-ack ...]
  → mini-Gall: route ack to agent on-agent arm
```

---

## 4. Identity

### The Keypair

Every Pluto node has a single **ed25519 keypair** that serves as its root identity.
This is the same keypair used for Nockchain participation (mining keys, wallet signing).
The keypair is generated once at node creation and stored encrypted at rest.

### Comet `@p` Derivation

The node's Urbit-compatible identity is a 128-bit comet `@p` derived from its public
key using the same algorithm Urbit uses for all comets:

```hoon
::  from zuse.hoon, ++ex:crub:crypto
++  fig                    ::  fingerprint
  ^-  @uvH
  (shaf %bfig pub)         ::  pub = ed25519 public key atom
```

Where `shaf` is:

```hoon
++  shaf  |=([a=@ b=@] (end 7 (shas a b)))
++  shas  |=([a=@ b=@] (shax (mix a (shax b))))
++  shax  ::  SHA-256 iterated
```

In concrete terms:

```
comet_@p = low_128_bits(SHA-256(XOR(0x62666967, SHA-256(ed25519_pubkey))))
```

This produces a valid 128-bit Urbit ship atom. The `pluto-identity` crate implements
this derivation in Rust (using the `sha2` crate for SHA-256).

A Pluto node's comet name is displayed in standard Urbit phonemic notation:
`~sampel-palnet-migfun-birdex--widtev-dicsem-difnyd-batdun` (128-bit = 8 syllable
pairs with the double-dash mid separator).

### Key File Format

```toml
# ~/.pluto/identity.toml
version = 1
private_key = "0x..."     # ed25519 private key, hex
public_key  = "0x..."     # ed25519 public key, hex
comet_p     = "~..."      # derived @p, for human reference
created_at  = 1750000000  # unix timestamp
```

### Identity Hierarchy

```
ed25519 keypair  (root — controls everything)
    │
    ├── comet @p        (Urbit network identity, derived, cannot be changed)
    │
    ├── Nockchain pubkey  (same keypair, used for chain transactions)
    │
    └── attestation     (optional on-chain record binding the two — see §15)
```

---

## 5. Runtime: NockApp

Pluto is built on the [NockApp](https://github.com/nockchain/nockchain) framework from
the `nockchain-new` repository. NockApp provides:

- A **pure-functional Nock kernel** executing Hoon-compiled code
- **Durable execution** via PMA (persistent memory arena) + SQLite event log
- **Driver abstraction**: async Rust tasks that send pokes and receive effects
- **Wire routing**: each poke carries `[source version tags...]` for dispatch
- **Peek/scry**: read-only state queries without side effects

Pluto adds no new runtime mechanisms — it uses NockApp as-is and extends it only
through new Rust drivers and a new Hoon kernel.

### NockApp Dependency

Pluto takes `nockapp` and `nockvm` as Cargo dependencies from the nockchain-new
repository. The Hoon compiler (`hoonc`) is also from that repository.

---

## 6. Kernel Structure

The Pluto kernel is a single compiled Hoon/Nock program (`.jam` file). Internally it
is structured as follows:

```
pluto kernel
└── wrapper.hoon (NockApp fort interface)
    └── pluto-outer.hoon
        ├── lull.hoon        (Gall-compatible type definitions)
        ├── zuse.hoon        (standard library — subset of Urbit zuse)
        └── vane/
            ├── gall.hoon    (mini-Gall — see §7)
            ├── behn.hoon    (timer dispatch stub)
            └── eyre.hoon    (HTTP dispatch stub)
```

The kernel entry point is `pluto-outer.hoon`, which:
1. Initializes vane state (Gall yokes, Behn timers, Eyre routes)
2. Dispatches incoming pokes by wire prefix to the appropriate vane
3. Collects effects from vanes and returns them as a list to NockApp
4. Implements `peek` by routing path queries to the appropriate vane or agent

### Poke Wire Conventions

| Wire prefix | Dispatched to |
|---|---|
| `[%ames src-@p agent ...]` | Gall: foreign agent poke/watch |
| `[%http req-id agent ...]` | Gall: local HTTP request to agent |
| `[%behn agent wire]` | Gall: timer firing for agent |
| `[%nockchain ...]` | Gall: chain event (wallet, identity) |
| `[%sys ...]` | Kernel: system-level (boot, upgrade) |

### Effect Tags

| Effect tag | Handled by |
|---|---|
| `[%ames rcvr plea/boon]` | pluto-ames driver |
| `[%http response]` | HTTP driver |
| `[%behn timer-set/timer-cancel]` | timer driver |
| `[%nockchain tx/peek]` | Nockchain driver |
| `[%mcp event]` | MCP/SSE driver |
| `[%log level text]` | logging driver (tracing) |

---

## 7. Mini-Gall Vane

The centerpiece of Pluto's userspace. A Gall-compatible agent execution vane
implemented as a Hoon core inside the Pluto kernel.

### Design Goals

- **Wire-compatible with Urbit Gall**: agents written for Urbit Gall should be
  portable to Pluto with only cosmetic changes (no Clay imports, no Jael tasks, etc.).
- **Error-isolated**: one crashing agent does not kill others. Every agent dispatch
  uses `mule` trap-and-recover.
- **Local-first**: inter-agent messaging is pure Hoon function calls through the
  vane's dispatch table, with no serialization overhead.
- **Simple**: no hot-reload, no mark tubes, no Fine encryption in v1. Those can be
  added incrementally.

### Types (from lull.hoon)

These are taken directly from Urbit's `lull.hoon` and adapted for Pluto. The goal is
interface compatibility so agents can be ported.

```hoon
::  +$bowl: standard agent environment (injected on every arm call)
::
+$  bowl
  $+  pluto-agent-bowl
  $:  $:  our=ship       ::  this node's comet @p
          src=ship       ::  sender's @p (local driver or remote comet/planet)
          dap=term       ::  this agent's name
          sap=path       ::  provenance path (where this poke came from)
      ==
      $:  wex=boat       ::  outgoing subscriptions (map [wire dock] [acked path])
          sup=bitt       ::  incoming subscriptions (map duct [ship path])
      ==
      $:  act=@ud        ::  change counter (incremented each poke)
          eny=@uvJ       ::  entropy (injected by runtime)
          now=@da        ::  current time
          byk=beak       ::  source beak (stub: [our %pluto da+now])
  ==  ==

::  +$agent: the agent interface door
::
++  agent
  =<  form
  |%
  +$  step  (quip card form)

  +$  card  (wind note gift)

  +$  note
    $%  [%agent [=ship name=term] =task]   ::  message to local or remote agent
        [%arvo note-arvo]                  ::  request to a vane
        [%pyre =tang]                      ::  crash with error
    ==

  +$  task
    $%  [%watch =path]
        [%watch-as =mark =path]
        [%leave ~]
        [%poke =cage]
    ==

  +$  gift
    $%  [%fact paths=(list path) =cage]
        [%kick paths=(list path) ship=(unit ship)]
        [%watch-ack p=(unit tang)]
        [%poke-ack p=(unit tang)]
    ==

  +$  sign
    $%  [%poke-ack p=(unit tang)]
        [%watch-ack p=(unit tang)]
        [%fact =cage]
        [%kick ~]
    ==

  ++  form
    $_  ^|
    |_  bowl
    ++  on-init    *(quip card _^|(..on-init))
    ++  on-save    *vase
    ++  on-load    |~(old=vase *(quip card _^|(..on-init)))
    ++  on-poke    |~([mark vase] *(quip card _^|(..on-init)))
    ++  on-watch   |~(path *(quip card _^|(..on-init)))
    ++  on-leave   |~(path *(quip card _^|(..on-init)))
    ++  on-peek    |~(path *(unit (unit cage)))
    ++  on-agent   |~([wire sign] *(quip card _^|(..on-init)))
    ++  on-arvo    |~([wire sign-arvo] *(quip card _^|(..on-init)))
    ++  on-fail    |~([term tang] *(quip card _^|(..on-init)))
    --
  --
```

### Vane State

```hoon
+$  gall-state
  $:  yokes=(map term yoke)
      blocked=(map term (list blocked-move))
  ==

+$  yoke
  $:  agent=(each agent:agent vase)  ::  %& live, %| dormant (saved vase)
      bitt=bitt                      ::  incoming subscriptions
      boat=boat                      ::  outgoing subscriptions
  ==

+$  blocked-move
  $:  =duct
      =routes
      move=(either deal unto)
  ==
```

### Dispatch

On an incoming poke `[wire cause]`:

```
wire = [%app agent-name ...]      → on-poke or on-arvo per remaining wire
wire = [%ames src agent-name ...] → foreign on-poke or on-agent
wire = [%behn agent-name sub-wire] → on-arvo [sub-wire [%behn %wake]]
wire = [%http req-id agent-name ...] → on-poke [%http-request ...]
```

The dispatch logic is a direct adaptation of Gall's `+mo` core, simplified by
removing the Arvo move system (replaced by the NockApp effect list).

### Error Isolation

Every agent arm dispatch is wrapped in `mule`:

```hoon
=^  result  ap-core
  %+  ap-mule  |.
  (on-poke:agent-core mark vase)
?:  ?=(%| -.result)
  ::  log error, send nack, continue
  ...
::  process cards normally
...
```

A crashing agent gets a `%poke-ack` with the crash trace; the vane state rolls back
for that agent only. All other agents are unaffected.

### Inter-Agent Messaging

When agent A emits `[%pass /wire %agent [our %agent-b] [%poke mark vase]]`:

1. If `%agent-b` is in `yokes`, dispatch directly (local call, no serialization).
2. If `%agent-b` is not found, queue in `blocked` until it starts.
3. If `ship ≠ our`, produce an `[%ames ship plea ...]` effect for the Ames driver.

### Subscription Model

`bitt` (incoming) and `boat` (outgoing) subscription tables follow Gall exactly:

```hoon
+$  bitt  (map duct [ship path])    ::  who is watching us and on what path
+$  boat  (map [wire dock] [acked path])  ::  what we are watching remotely
```

`%watch` / `%leave` / `%fact` / `%kick` semantics are identical to Gall.

---

## 8. Ames Driver

The Ames driver is a Rust `IODriverFn` that speaks the Urbit Ames wire protocol over
UDP, enabling Pluto nodes to communicate with any Urbit ship.

### Protocol Summary

Ames is Urbit's encrypted P2P networking protocol. It provides:
- **Authenticated delivery**: every packet is tied to a verified ship identity
- **Ordered flows**: "bones" ensure messages in a flow arrive in order
- **Reliable delivery**: ack/nack per message with retransmission
- **Encrypted content**: AES-256-SIV with keys from ECDH key exchange

Ames runs over **UDP**. There is no TCP fallback.

### Packet Types

**Open packet** (key exchange / comet attestation):

Used when two ships have not yet established a session, or when a comet needs to
prove its identity. An open packet contains:

```hoon
+$  open-packet
  $:  sndr=ship
      rcvr=ship
      sndr-life=@    ::  always 1 for comets
      rcvr-life=@    ::  receiver's current life
      public-key=@   ::  sender's ed25519 public key
      signature=@    ::  sign((jam [sndr sndr-life public-key]))
  ==
```

The receiving ship verifies: `(shaf %bfig public-key) == sndr`. This is the
comet self-attestation: the ship's name is literally the hash of its public key.

**Shut packet** (encrypted normal traffic):

```hoon
+$  shut-packet
  $:  sndr-tick=@    ::  low 4 bits of sender's life
      rcvr-tick=@    ::  low 4 bits of receiver's life
      bone=@         ::  flow identifier
      meat=message-meat
  ==

+$  message-meat
  $%  [%& fragment-num=@ =fragment]  ::  message fragment
      [%| ack-meat]                  ::  ack/nack
  ==
```

Encrypted with AES-256-SIV using symmetric key derived from ECDH:

```hoon
symmetric-key = (shar:ed:crub our-private-key their-public-key)
```

### Packet Wire Format

The on-wire encoding (`+etch-shot` in Ames vane) packs ship class, sender, receiver,
and content into a compact binary format. Ship sizes by class:

| Class | Size |
|---|---|
| Galaxy (8-bit) | 1 byte |
| Star (16-bit) | 2 bytes |
| Planet (32-bit) | 4 bytes |
| Moon (64-bit) | 8 bytes |
| Comet (128-bit) | 16 bytes |

The Rust implementation in `pluto-ames/src/packet.rs` must exactly match `+etch-shot`
and `+sift-shot` in Urbit's Ames vane. The authoritative reference is
`urbit/vere/noun/jets/e/ames.c` in the Vere repository.

### Bones (Ordered Flows)

Bones are per-ship-pair ordered message flows:

- Even bone `2n`: forward flow, A → B pleas
- Odd bone `2n+1`: reverse flow, B → A boons (responses to bone `2n`)
- Bone 0 / bone 1: the default plea/boon pair for most messages

Each bone maintains a send sequence and an ack sequence. Messages must be acked in
order; gaps cause the receiver to nack.

### Galaxy Routing

Comets cannot be directly reached unless they have a known public IP. They register
their UDP lane (IP:port) with their sponsor galaxy, and the galaxy relays packets
addressed to them.

Galaxy list: all 256 galaxies are well-known. Their Azimuth public keys are
hardcoded in `pluto-ames/src/galaxy.rs` (stable, rarely if ever rotate).

At startup, the Ames driver:
1. Sends a `%keen` / subscription to the sponsor galaxy to register our lane.
2. Begins listening on a UDP port (configurable, default 31337 to avoid conflict
   with Vere's 34343).
3. Handles relayed packets from the galaxy for our `@p`.

### Jael Integration

For non-comet ships (planets, stars, galaxies), the symmetric key requires their
Azimuth public key. The Ames driver calls into `pluto-jael` (§9) to resolve:

```rust
async fn get_peer_keys(ship: &ShipName) -> Result<(Life, PublicKey)>
```

### Driver State

```rust
pub struct AmesState {
    our: ShipName,              // our comet @p
    our_life: u8,               // always 1 for comets
    private_key: ed25519::SecretKey,
    public_key: ed25519::PublicKey,
    peers: HashMap<ShipName, PeerState>,
    galaxy_lane: SocketAddr,    // our sponsor galaxy's UDP address
    our_lane: SocketAddr,       // our public-facing UDP address
}

pub struct PeerState {
    pub_key: Option<ed25519::PublicKey>,
    life: Option<u8>,
    symmetric_key: Option<[u8; 32]>,
    bones: HashMap<u64, BoneState>,
    lane: Option<SocketAddr>,
}

pub struct BoneState {
    next_send: u64,
    next_ack: u64,
    pending: BTreeMap<u64, PendingMessage>,
}
```

### Gall Message Encoding over Ames

When an agent issues `[%pass /wire %agent [ship %app] [%poke %mark noun]]`, the
Ames driver encodes this as a plea with path `/ge/app` (Gall's namespace prefix)
and payload `[%0 %m mark noun]` — matching the `$ames-request` type in Urbit Gall:

```hoon
+$  ames-request
  $%  [%m =mark noun=*]    ::  poke
      [%s =path]           ::  watch
      [%l =mark =path]     ::  watch-as
      [%u ~]               ::  leave
  ==
```

The receiving Urbit ship's Gall vane handles this exactly as it handles any foreign
agent request. The Pluto node is indistinguishable from a comet running Urbit.

---

## 9. Jael Driver

Jael is Urbit's key management vane. In Pluto, `pluto-jael` is a Rust service that
performs the same function: maintaining a cache of ship `@p` → `(life, public-key)`
mappings.

### Key Sources

**Galaxies**: Hardcoded. Galaxy keys are stable and well-known; they are embedded
in `pluto-jael/src/galaxies.rs` as a static table.

**Stars and Planets**: Fetched from the Azimuth Ethereum contract. The Azimuth
contract ABI exposes `getPoint(uint32 ship)` which returns `(keys, life, rift, ...)`.
The `pluto-jael` crate makes Ethereum JSON-RPC calls (Infura/Alchemy or a local node)
to resolve these.

**Other Comets**: Received via self-attestation in Ames open packets. When we receive
an open packet from a comet, we verify `(shaf %bfig public-key) == sndr` and cache
the result.

**Pluto Nodes**: Same as comets — self-attested. Optionally, Pluto nodes can also
be looked up via the Nockchain identity registry (§15).

### Caching

```rust
pub struct JaelCache {
    entries: HashMap<ShipName, JaelEntry>,
}

pub struct JaelEntry {
    life: u8,
    public_key: ed25519::PublicKey,
    fetched_at: SystemTime,
}
```

Cache entries expire after 24 hours. Key rotation events from Azimuth are not
watched in real time in v1; stale cache entries are evicted on next use if they
fail signature verification.

### Ethereum RPC

The Azimuth contract address is `0x223c067F8CF28ae173EE5CafEa60cA44C335fecB`
on Ethereum mainnet. The relevant call is `getKeys(uint32 point)` which returns
the encryption and authentication public keys and the current life.

Pluto uses `ethers-rs` or `alloy` for the Ethereum RPC client. This is the only
Ethereum dependency in the entire Pluto stack — and it is optional in v1 (see
"Galaxy Relay" below).

### Galaxy Relay Mode (Optional)

Rather than querying Ethereum directly, Pluto can ask its sponsor galaxy for a ship's
public keys. This is how Urbit itself works when a new ship contacts a galaxy for the
first time. This mode avoids any Ethereum dependency during development.

The galaxy responds with a key response over Ames (mirroring Jael's behavior). This
is simpler to bootstrap but adds a trusted third party (the galaxy) to the key
exchange.

---

## 10. Other Drivers and Vane Stubs

### %behn (Timer Vane)

NockApp already has `make_timer_driver`. Pluto extends it to be agent-aware.

Each timer is tagged with `[agent-name wire]`. When a timer fires, the Behn driver
sends a kernel poke:
```
wire = [%behn agent-name sub-wire]
cause = [%behn %wake ~]
```

The mini-Gall vane routes this to `on-arvo` of the named agent.

Agents set timers via cards:
```hoon
[%pass /my-wire %arvo %b %wait (add now ~m5)]
```

The kernel translates `%b` (Behn) arvo notes into `[%behn timer-set ...]` effects
consumed by the timer driver.

### %eyre (HTTP Server)

NockApp already has an HTTP driver. Pluto extends it to route requests to agents.

URL pattern: `http://localhost:PORT/app/{agent-name}/{path...}`

The HTTP driver sends pokes:
```
wire = [%http req-id agent-name path...]
cause = [%http-request method url body headers]
```

Agents handle HTTP requests via `on-poke` with mark `%http-request` and respond
by emitting `[%give %fact ~ %http-response ...]` cards. This matches Urbit's Eyre
agent binding model closely enough that agents written for Eyre can be ported.

### %iris (HTTP Client)

New Rust driver for outbound HTTP requests. Agents issue:
```hoon
[%pass /wire %arvo %i %request request-record]
```

The Iris driver makes the request and returns the response via:
```
wire = [%iris req-id agent-name sub-wire]
cause = [%iris %response status headers body]
```

### %dill (Terminal / Logging)

Minimal stub. `%slog` effects are forwarded to the Rust tracing subsystem.
There is no interactive terminal in v1. The `%dill` vane stub accepts `%text`
and `%talk` tasks and emits them as `%log` effects.

### Filesystem / Clay

No Clay vane. All agents are compiled into the kernel at build time. There is no
hot-reload in v1.

Agents that need persistent key-value storage use the `%vault` agent (§11) via
inter-agent messaging, rather than Clay's scry namespace.

---

## 11. Standard Agents

Pluto ships with a small set of built-in agents compiled into the default kernel.

### `%hood` (System Agent)

The system management agent. Responsibilities:
- Receives `%kiln`-equivalent tasks (in Pluto: `%pluto-sys` mark) for agent
  lifecycle management
- Handles `on-load` chains during kernel upgrades
- Exposes a scry namespace listing running agents and their status
- Manages the `blocked` queue: when agents are installed in order, `%hood` fires
  the `%init` poke that clears blocked moves

### `%pluto-id` (Identity Agent)

Exposes the node's identity and handles attestation.

Scry paths:
- `/x/our` → `[%atom %p our]` — this node's `@p`
- `/x/pubkey` → `[%atom %ux pubkey]` — ed25519 public key hex
- `/x/attestation` → attestation record if published on Nockchain

Pokes:
- `[%publish-attestation ~]` → triggers publishing an on-chain attestation
- `[%verify-peer ship=@p]` → look up and verify a peer's chain identity

Subscriptions:
- `/peers/{@p}` → watch for updates to a peer's attestation

### `%wallet` (Nockchain Wallet)

Port of the existing `nockchain-wallet` app to the mini-Gall agent interface.

The current wallet is a NockApp fort (`load`/`poke`/`peek` arms). Porting it to
a Gall agent involves:
1. Wrapping the existing state and logic in a `|_  bowl` door
2. Mapping existing poke types to `on-poke` dispatches by mark
3. Mapping existing peek paths to `on-peek` responses
4. Emitting `%fact` cards to subscribers on balance/transaction updates

Scry paths:
- `/x/balance` → current balance
- `/x/transactions` → transaction history
- `/x/keys` → list of managed keys

Subscriptions:
- `/balance` — notified on balance changes
- `/transactions` — notified on new transactions

### `%vault` (Key-Value Store)

A simple persistent storage agent that other agents can use as a lightweight
backing store.

Pokes:
- `[%put key=path value=cage]` — store a value
- `[%del key=path]` — delete a value

Subscriptions:
- `/watch/key/path...` — notified when a key changes

Scry:
- `/x/key/path...` — read a value

The vault uses NockApp's PMA for durability — data survives restarts automatically.

### `%graph` (Graph-Store Compatible)

A `%graph-store`-compatible agent enabling Pluto nodes to participate in Urbit
social applications (Groups, Talk, etc.).

Implements enough of the `%graph-store` poke/subscription interface that a Pluto
node can:
- Join an Urbit group hosted on a planet/star
- Post messages to a channel
- Receive and display messages from others

The mark types (`%graph-action`, `%graph-update`) must be Urbit-compatible for
the Ames wire encoding to work. These marks are embedded in the kernel at build
time.

---

## 12. MCP Integration

Pluto exposes all agents as an **MCP (Model Context Protocol) server**, making the
node immediately accessible to Claude, Cursor, and any other MCP-compatible AI tool.

This is directly inspired by Groundwire's `urbit-mcp` and `urbit-master` projects,
which did the same for Urbit ships.

### Architecture

A dedicated HTTP/SSE driver serves the MCP protocol on a configurable port
(default: 3001).

```
MCP Client (Claude)
    ↓ HTTP/SSE
pluto-mcp driver (Rust)
    ↓ kernel pokes/peeks
mini-Gall
    ↓
agents
```

### MCP Resources (Read)

Each agent's `on-peek` namespace becomes MCP resources:

```
resource URI: pluto:///{agent-name}/{path}
```

The MCP driver calls `kernel.peek([agent-name path...])` and returns the result
as a JSON-encoded noun. Agents that want to be MCP-friendly should return
human-readable types (not raw nouns) from `on-peek`.

### MCP Tools (Write)

Each agent's accepted poke marks become MCP tools:

```
tool name: {agent-name}__{mark}
tool input schema: derived from mark's JSON schema (if registered)
```

The MCP driver converts JSON tool call arguments to noun cages and sends them
as kernel pokes.

### MCP Event Streams

Agent subscriptions become SSE streams:

```
GET /mcp/events/{agent}/{path}
→ text/event-stream
→ each %fact on the path produces an SSE event
```

### Example: Wallet via Claude

```
User: "What's my Pluto wallet balance?"
Claude → MCP → GET pluto:///wallet/balance
Response: { "balance": "42.5 NKN", "usd": "$12.34" }

User: "Send 1 NKN to ~sampel-palnet"
Claude → MCP tool wallet__send-nkn { to: "~sampel-palnet", amount: "1" }
Response: { "tx-hash": "0x...", "status": "pending" }
```

---

## 13. Lightning Integration

Directly inspired by Groundwire's Volt project (Lightning for Urbit).

### `%lightning` Agent

An agent that wraps a Lightning Network node (LND or CLN) via its gRPC API.

The agent's state:
```hoon
+$  lightning-state
  $:  connected=?
      channels=(map channel-id channel)
      pending-payments=(map payment-hash payment)
      invoices=(map payment-hash invoice)
  ==
```

Pokes:
- `[%pay invoice=@t]` — pay a BOLT-11 invoice
- `[%create-invoice amount=@ memo=@t]` — create a receivable invoice
- `[%open-channel node=pubkey amount=@]` — open a payment channel
- `[%close-channel channel-id=@]` — close a channel

Subscriptions:
- `/channels` — stream channel state changes
- `/payments` — stream payment confirmations
- `/invoices` — stream received payments

Scry:
- `/x/balance` — total Lightning balance
- `/x/channels` — all channels and their state
- `/x/node-info` — connected LND/CLN node info

### LND/CLN gRPC Driver (Rust)

A `pluto-lightning` Rust crate that wraps the LND REST API or CLN gRPC:

```rust
pub struct LightningDriver {
    client: LndClient,  // or ClnClient
    macaroon: String,
}
```

When the kernel emits `[%lightning %pay invoice=...]`, the driver submits the
payment and pokes back `[%lightning %payment-result ...]` on completion.

### NKN ↔ Sats Bridge

The `%wallet` and `%lightning` agents can coordinate cross-asset swaps:

1. `%wallet` receives a `[%lightning-swap nkn-amount]` poke
2. It notifies `%lightning` to create a hold invoice for the equivalent sats
3. `%wallet` creates a Nockchain transaction sending NKN to the bridge address
4. Bridge (off-chain or via a third party) settles the Lightning invoice

The atomic swap mechanics require a bridge operator in v1; trustless atomic swaps
are a v2 goal.

---

## 14. Nockchain Integration

Pluto is a Nockchain-native node. The Nockchain connection is not a peripheral
feature — it is the identity and economic substrate.

### Nockchain Driver

The `pluto-nockchain` Rust driver connects to a Nockchain full node via gRPC
(or runs one in-process). It mediates all chain interactions.

The driver monitors:
- The Nockchain mempool and confirmed blocks
- Balance updates for the node's keypair
- Identity attestation records for looked-up `@p` values

### Integration with `%wallet`

The `%wallet` agent drives the Nockchain driver via effects:
```
[%nockchain %send tx-noun]     → driver submits transaction
[%nockchain %watch-balance]    → driver subscribes to balance updates
[%nockchain %peek path]        → driver queries chain state
```

The driver returns chain events as kernel pokes:
```
wire = [%nockchain %balance-update]
wire = [%nockchain %tx-confirmed tx-hash]
wire = [%nockchain %attestation-found @p]
```

---

## 15. Attestation Model

A Pluto node has two identities: an Urbit comet `@p` and a Nockchain keypair.
Attestation binds them, proving co-ownership without merging the keys.

### On-Chain Attestation

An attestation is a Nockchain transaction with a `%pluto-attestation` note:

```hoon
+$  attestation
  $:  %pluto-attestation
      comet=@p               ::  the comet @p being attested
      nockchain-pubkey=@ux   ::  the attesting node's pubkey
      signature=@ux          ::  sign((jam [%attest comet nockchain-pubkey]))
                             ::  signed by the ed25519 private key
  ==
```

Since the comet `@p` is derived from the same ed25519 key as the Nockchain pubkey,
the signature verifies both:
- The private key corresponding to `nockchain-pubkey` was used to sign
- The same private key corresponds to `(shaf %bfig nockchain-pubkey) == comet`

No trusted third party needed. The math connects the two identities.

### Lookup Protocol

When Pluto node A wants to verify the chain identity of Pluto node B (whose `@p`
it knows from Ames):

1. A queries its `%pluto-id` agent: `on-poke [%verify-peer B-@p]`
2. `%pluto-id` pokes the Nockchain driver: `[%nockchain %find-attestation B-@p]`
3. Driver scans chain for `[%pluto-attestation B-@p ...]` records
4. Returns `nockchain-pubkey` and verifies the signature
5. A now knows B's Nockchain pubkey and can verify B's chain balance, history, etc.

### Social Implications

This attestation creates a bridge between two reputation systems:
- Urbit social reputation (what apps you're in, your social graph)
- Nockchain economic reputation (balance, transaction history, age of account)

Apps can gate access based on either or both. For example:
- A private group might require a minimum NKN balance (economic gate via Nockchain)
- A financial service might require an active Urbit social presence (social gate)

---

## 16. Repository Layout

```
~/zorp/pluto/
├── Cargo.toml              # workspace
├── Cargo.lock
├── BUILD.bazel             # Hoon compilation (via hoonc from nockchain-new)
├── MODULE.bazel
├── flake.nix               # Nix build (optional)
├── Makefile                # common targets
│
├── SPEC.md                 # this document (canonical)
├── START_HERE.md
├── ARCHITECTURE.md
├── PROTOCOL.md
├── DECISIONS/
│   └── README.md
│
├── docs/
│   ├── AMES.md             # Ames protocol implementation detail
│   ├── IDENTITY.md         # comet @p derivation, key formats
│   ├── GALL.md             # mini-Gall design (adapted from nockchain-new)
│   └── ATTESTATION.md      # attestation protocol detail
│
├── crates/
│   ├── pluto/              # main binary
│   │   └── src/
│   │       ├── main.rs     # CLI, boot, driver wiring
│   │       └── setup.rs    # add_io_driver calls
│   │
│   ├── pluto-identity/     # keypair + comet @p derivation
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── keypair.rs  # ed25519 generation, storage
│   │       └── comet.rs    # shaf %bfig derivation, @p formatting
│   │
│   ├── pluto-ames/         # Ames UDP driver
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── driver.rs   # NockApp IODriverFn
│   │       ├── packet.rs   # shot encode/decode (open + shut)
│   │       ├── session.rs  # per-peer session state, ECDH
│   │       ├── bone.rs     # ordered flow / ack state machine
│   │       ├── galaxy.rs   # hardcoded galaxy keys + UDP addresses
│   │       └── lane.rs     # UDP socket management, NAT traversal
│   │
│   ├── pluto-jael/         # Azimuth key cache
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── azimuth.rs  # Ethereum RPC → Azimuth contract calls
│   │       ├── cache.rs    # in-memory + disk cache
│   │       └── galaxies.rs # hardcoded galaxy public keys
│   │
│   ├── pluto-lightning/    # Lightning (LND/CLN) gRPC driver
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── driver.rs   # NockApp IODriverFn
│   │       ├── lnd.rs      # LND REST API client
│   │       └── cln.rs      # CLN gRPC client (future)
│   │
│   └── pluto-mcp/          # MCP server
│       └── src/
│           ├── lib.rs
│           ├── driver.rs   # NockApp IODriverFn
│           ├── server.rs   # HTTP/SSE MCP protocol
│           └── schema.rs   # noun → JSON schema bridge
│
├── hoon/
│   ├── sys/
│   │   ├── lull.hoon       # Gall-compatible types
│   │   └── zuse.hoon       # standard library (Urbit zuse subset)
│   ├── vane/
│   │   ├── gall.hoon       # mini-Gall vane
│   │   ├── behn.hoon       # timer dispatch stub
│   │   └── eyre.hoon       # HTTP dispatch stub
│   ├── app/
│   │   ├── hood.hoon       # system agent
│   │   ├── pluto-id.hoon   # identity agent
│   │   ├── wallet.hoon     # Nockchain wallet (ported)
│   │   ├── vault.hoon      # key-value store
│   │   ├── lightning.hoon  # Lightning agent
│   │   └── graph.hoon      # graph-store compatible
│   └── outer.hoon          # kernel entry point (NockApp fort)
│
└── kernels/
    └── .gitkeep            # compiled .jam files are build artifacts
```

---

## 17. Phased Roadmap

### Phase 0: Repository Bootstrap

- [ ] Initialize Cargo workspace with `nockapp` dependency
- [ ] Port BUILD.bazel setup from nockchain-new for Hoon compilation
- [ ] Scaffold all crate directories (empty libs)
- [ ] Write `hoon/outer.hoon` as a trivial NockApp fort (echo kernel)
- [ ] Confirm `hoonc` can compile and `nockapp` can run it

### Phase 1: Mini-Gall (Local Only)

- [ ] Write `hoon/sys/lull.hoon` (bowl, agent, card types)
- [ ] Write `hoon/vane/gall.hoon` (yokes map, dispatch, mule isolation)
- [ ] Wire `%behn` timer driver to be agent-aware
- [ ] Wire HTTP driver to route `/app/{agent}` to agents
- [ ] Implement `%hood`, `%vault` agents
- [ ] Port `%wallet` agent from nockchain wallet
- [ ] Test: local poke/peek/subscription between agents

### Phase 2: Identity

- [ ] `pluto-identity` crate: keypair generation + `shaf %bfig` derivation
- [ ] Key file format + CLI: `pluto init`, `pluto id`
- [ ] Thread `our` into kernel boot call
- [ ] Thread `src` from driver wire into bowl
- [ ] `%pluto-id` agent: expose identity via scry

### Phase 3: Ames

- [ ] `pluto-ames` crate: open packet encode/decode + comet self-attestation
- [ ] `pluto-ames`: ECDH session key derivation (AES-256-SIV)
- [ ] `pluto-ames`: shut packet encode/decode
- [ ] `pluto-ames`: bone state machine (ack/nack, retransmit)
- [ ] `pluto-jael` crate: hardcoded galaxy keys, comet self-attestation cache
- [ ] Galaxy registration: send lane to sponsor galaxy at startup
- [ ] Test: poke a real Urbit ship from Pluto; receive a poke from a real Urbit ship
- [ ] `pluto-jael`: Ethereum RPC Azimuth lookup for planets/stars

### Phase 4: Ecosystem

- [ ] `%graph` agent (graph-store compatible)
- [ ] `pluto-mcp` crate and MCP server driver
- [ ] `pluto-lightning` crate and `%lightning` agent (LND integration)
- [ ] Attestation: write and read on-chain records
- [ ] `%pluto-id` agent: full attestation flow

### Phase 5: Pluto-Native P2P

- [ ] Pluto-native protocol over libp2p (faster than Ames for Pluto-to-Pluto)
- [ ] Pluto relay network (optional, for Pluto nodes behind NAT)
- [ ] Nockchain-based Pluto identity registry (on-chain `@p` → pubkey)

---

## 18. Relationship to Urbit

| Dimension | Urbit | Pluto |
|---|---|---|
| **Identity** | Azimuth point (Ethereum, cost $) | ed25519 keypair → comet `@p` (free) |
| **Network membership** | Purchase/sponsor required | Self-signed, always free |
| **Ames** | Native (Vere implements) | Implementing as UDP driver |
| **Gall** | Full vane (hot-reload, marks, Fine) | Mini-Gall (compatible interface) |
| **Clay** | Typed versioned filesystem | None (build-time compilation) |
| **Behn** | Full timer vane | Timer driver (NockApp) |
| **Eyre** | Full HTTP vane | HTTP driver (NockApp) |
| **Runtime** | Vere (C) + Arvo (Hoon) | NockApp (Rust) + Hoon kernel |
| **Chain** | Ethereum (Azimuth) | Nockchain + optional Eth (Jael) |
| **Payments** | None native | Lightning + Nockchain |
| **AI access** | Via Groundwire MCP | Native MCP driver |
| **Governance** | Tlon / Urbit Foundation | None |

### Compatibility Commitments

Pluto commits to:
- Being a valid Ames peer (indistinguishable from a comet to other ships)
- Implementing the Gall agent interface faithfully enough for agent portability
- Accepting pokes from and sending pokes to real Urbit ships

Pluto does not commit to:
- Full Clay compatibility (no desk/case system)
- Gall mark validation (marks are advisory in v1)
- Supporting all Arvo vane task types

---

## 19. Relationship to Groundwire

Groundwire (gwbtc) is a fiscally-sponsored project building Bitcoin + Urbit
integration. Pluto draws heavily on their work for inspiration and, where licenses
allow, potentially code.

| Groundwire Component | Pluto Equivalent | Notes |
|---|---|---|
| **Volt** (Lightning for Urbit) | `%lightning` agent | Direct inspiration |
| **urbit-mcp** (MCP for Urbit) | `pluto-mcp` driver | Direct inspiration |
| **Groundwire Desk** (Bitcoin attestation) | Attestation model (§15) | Adapted for Nockchain |
| **SPV wallet** | Nockchain wallet (different chain, same idea) | Parallel |
| **hoon-rs** (Rust Hoon tooling) | Using nockchain-new hoonc | May share LSP work |
| **Vitriol** (on-chain access control) | Agent-level policy gates | Future |
| **Ursockets** (WebSocket for Urbit) | MCP SSE streams | Similar problem |
| **Grubbery** (process management) | NockApp driver lifecycle | Different approach |

Key difference: Groundwire builds *on top of* Urbit (as a desk/agent). Pluto builds
an *alternative implementation* that participates in the same network. They are
complementary, not competing — a Groundwire-equipped Urbit ship can talk to a Pluto
node over Ames.

---

*End of Pluto Specification*
