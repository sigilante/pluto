# Pluto Ames Driver: Protocol Notes

The Ames driver is the most technically demanding component of Pluto. This document
captures implementation notes and open questions. The authoritative reference is
Urbit's Ames vane (`urbit/arvo/sys/vane/ames.hoon`) and Vere's jet layer
(`urbit/vere/noun/jets/e/ames.c`).

## Packet Structure

### The `$shot` (wire packet)

```hoon
+$  shot
  $:  dyad=[sndr=ship rcvr=ship]
      req=?              ::  %.y = plea, %.n = boon
      sam=?              ::  %.y = not relayed, %.n = relayed
      sndr-tick=@        ::  low 4 bits of sender's life
      rcvr-tick=@        ::  low 4 bits of receiver's life
      content=@          ::  open or encrypted body
  ==
```

### Wire Encoding (`+etch-shot`)

The on-wire format is a variable-length binary packet:

```
byte 0:
  bits 0-3:  sndr-tick (low 4 bits of sender life)
  bits 4-7:  rcvr-tick (low 4 bits of receiver life)

byte 1:
  bit 0:     req (1 = plea, 0 = boon)
  bit 1:     sam (1 = not-relayed, 0 = relayed)
  bits 2-3:  sndr class (0=galaxy,1=star,2=planet,3=moon/comet)
  bits 4-5:  rcvr class
  bits 6-7:  reserved

bytes 2+:
  sender @p  (1/2/4/8/16 bytes by class, little-endian)
  receiver @p
  content    (remainder)
```

**TODO**: Verify exact bit layout against `+etch-shot` source. The above is
reconstructed from Ames vane inspection and may have minor errors. Do not ship
without testing against a live Urbit ship.

### Open Packet Content

Used for comet attestation and key exchange:

```
jam([signature signed])
  where signed = jam(open-packet)
  where open-packet = [sndr rcvr sndr-life rcvr-life public-key]
```

The signature is over `signed` (the jammed open-packet), not over content directly.
`signature = (sign:as:crub (shaf %self signed))` — sign the hash, not the raw bytes.

### Shut Packet Content

Used for all normal traffic once session is established:

```
[siv len cyf]  = (en:sivc:aes:crypto (shaz symmetric-key) vec payload)
  where vec     = ~[sndr rcvr sndr-life rcvr-life]
  where payload = jam(shut-packet)
```

AES-256-SIV provides nonce-free authenticated encryption. The vector (`vec`) serves
as associated data for the SIV construction.

## Symmetric Key Derivation

```hoon
symmetric-key = (shar:ed:crub our-privkey their-pubkey)
```

This is standard X25519 ECDH. In Rust:

```rust
use x25519_dalek::{StaticSecret, PublicKey};

fn derive_symmetric_key(
    our_privkey: &[u8; 32],
    their_pubkey: &[u8; 32],
) -> [u8; 32] {
    let secret = StaticSecret::from(*our_privkey);
    let public = PublicKey::from(*their_pubkey);
    secret.diffie_hellman(&public).to_bytes()
}
```

Note: ed25519 and X25519 use different key formats. Urbit's `++crub` converts
between them. The `pluto-ames` crate must implement the same conversion
(or use a crate that does, like `ed25519-dalek` with the `convert` feature).

## Bone State Machine

```
State per bone (direction: us → them):

  next_message_to_send: u64   (starts at 0)
  next_ack_expected:    u64   (starts at 0)
  unacked:              BTreeMap<u64, Message>

On send:
  fragment message into MTU-sized pieces
  assign sequence number next_message_to_send
  next_message_to_send += 1
  store in unacked
  send all fragments

On receive ack for seq N:
  if N == next_ack_expected:
    remove from unacked
    next_ack_expected += 1
    deliver to kernel

On receive nack for seq N:
  retransmit message N

Retransmit timer: exponential backoff, max 30s
```

Bones are per `(our, their)` ship pair. Each new %watch or distinct %poke flow
gets its own bone. Bone numbering is even (forward) and odd (reverse) as pairs.

## Galaxy Registration

At startup, after generating/loading the keypair:

1. Derive sponsor galaxy: `(sein:title our-@p)` → galaxy `@p`
2. Look up galaxy UDP address (hardcoded in `galaxy.rs`)
3. Send a `%ping` or registration packet to the galaxy
4. Galaxy stores our lane (IP:port) and relays future packets to us

The registration packet is an open packet addressed to the galaxy. The galaxy
then knows to relay packets addressed to our `@p` to our UDP lane.

**Open question**: Does the current Urbit galaxy code automatically register comets
on first contact, or is there an explicit registration step? Need to test against
a live galaxy.

## STUN / NAT Traversal

If our public IP is unknown (behind NAT), we need STUN or similar to discover it.

Options for v1:
1. Require operator to configure public IP/port explicitly (simplest)
2. Use STUN to discover public endpoint
3. Rely entirely on galaxy relay (no direct lane needed)

Option 3 (relay-only) is simplest for initial development. Latency is higher but
correctness is easier to guarantee.

## Open Questions

1. **Exact packet format**: The bit layout above needs verification against Vere source.
   Need to capture a real Ames packet and decode it manually.

2. **Comet sponsorship mechanics**: Does a galaxy automatically accept all comets, or
   must they be explicitly sponsored? If the latter, which galaxies accept all comets?
   `~zod` and `~marzod` historically accept all.

3. **Life for comets**: Comets always have `life=1` and cannot rotate keys. This is
   correct per Ames spec. Confirm this does not cause issues in practice.

4. **MTU**: What is the Ames packet MTU? Urbit uses 1024 bytes by default for the
   content payload. Messages larger than MTU are fragmented.

5. **Galaxy key rotation**: Galaxy keys are "stable" but can technically rotate via
   Azimuth. How often does this happen? Do we need to check Azimuth for galaxies
   or can we hardcode them for years?

6. **Rift**: Urbit ships have a "rift" (breach counter). Comets can only breach once
   (life stays 1). We need to handle `%breach` notifications from other ships
   gracefully.

## References

- `urbit/arvo/sys/vane/ames.hoon` — definitive Gall-side spec
- `urbit/vere/` — definitive wire format (C jets)
- Urbit documentation: https://developers.urbit.org/reference/arvo/ames/overview
- Groundwire urcrypt: native crypto for Urbit (may have reusable Ames crypto)
