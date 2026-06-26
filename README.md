# Pluto

> *Not-Mars.* A NockApp-based personal computing node that participates in the Urbit
> network as a comet, rooted in Nockchain for identity and payments.

**Status**: Pre-alpha / specification phase

## Quick Summary

Pluto is an "off-Urbit Urbit" — a sovereign personal server that:

- Runs **Gall-compatible agents** (Urbit apps) on a pure Rust/Nock runtime
- **Speaks Ames** to communicate with real Urbit ships as a self-signed comet
- Is **rooted in Nockchain** rather than Ethereum/Azimuth
- Has **Lightning** and **MCP** (AI tool) integration built in

Your Pluto node gets a comet `@p` (like `~sampel-palnet-...`) derived from its
ed25519 keypair — the same keypair used for Nockchain. Free, permanent, no sponsor
required.

## Read the Spec

**[SPEC.md](./SPEC.md)** is the canonical document. Start there.

## Architecture in One Diagram

```
User Agents (Hoon): %wallet  %vault  %lightning  %graph ...
       ↕ Gall agent interface (on-poke, on-watch, on-peek, on-arvo ...)
Mini-Gall Vane (Hoon): dispatch, subscriptions, error isolation
       ↕ NockApp kernel (poke / peek / effects)
NockApp Runtime (Rust): PMA persistence, event log, driver framework
       ↕ Rust drivers
Ames  HTTP  Timer  Jael  Nockchain  Lightning  MCP
 UDP  HTTP  tokio  Eth    gRPC       gRPC     HTTP/SSE
```

## Groundwire

Pluto draws heavily on [Groundwire's](https://groundwire.io) work bridging Bitcoin
and Urbit — particularly Volt (Lightning), urbit-mcp, and their attestation model.
Groundwire builds on top of Urbit; Pluto builds an alternative implementation that
participates in the same network.

## Name

Urbit is Mars. Pluto is not Mars.
