# Pluto Identity: Comet `@p` Derivation

## The Math

Every Pluto node has one ed25519 keypair. Its Urbit-compatible identity (comet `@p`)
is derived from the public key using the same algorithm Urbit uses for all comets.

From `++fig:ex:crub:crypto` in Urbit's `zuse.hoon`:

```hoon
++  fig                    ::  fingerprint
  ^-  @uvH                 ::  128-bit unsigned
  (shaf %bfig pub)         ::  pub = ed25519 public key as atom
```

Where the standard library functions are:

```hoon
++  shaf  |=([a=@ b=@] (end 7 (shas a b)))     ::  low 128 bits of shas
++  shas  |=([a=@ b=@] (shax (mix a (shax b)))) ::  keyed SHA-256
++  shax  |=(a=@ (shax:sha (jam a)))             ::  SHA-256 of jam'd atom
```

Concretely in Rust:

```rust
fn comet_name(pubkey: &[u8; 32]) -> u128 {
    // shax(pubkey) = SHA-256(SHA-256(pubkey_as_jammed_atom))
    // shas(%bfig, pubkey) = SHA-256(XOR(%bfig_atom, shax(pubkey)))
    // fig = low 128 bits of shas result
    let label: [u8; 32] = atom_to_32bytes(0x62_66_69_67u64); // %bfig
    let inner = sha256(sha256(jam_atom(pubkey)));
    let outer = sha256(xor_32bytes(label, inner));
    u128::from_le_bytes(outer[..16].try_into().unwrap())
}
```

Note: the exact `jam` encoding of the pubkey atom matters and must match Nock's `jam`
function. The `pluto-identity` crate implements this using `sword` (from nockvm) for
the `jam` step, then `sha2` for the hash steps.

## Verification

When a Pluto node sends an Ames open packet to another ship, the receiver verifies:

```hoon
?>  =(sndr.shot fig:ex:crub)  ::  comet's name == hash of its public key
?>  (safe:as:crub signature signed)  ::  signature checks out
```

This is why the comet identity is self-certifying: anyone can verify the binding
between the `@p` name and the public key without consulting any external registry.

## The `@p` Format

A 128-bit atom is formatted in Urbit's phonemic notation as 8 syllable pairs
with a double dash in the middle:

```
~sampel-palnet-migfun-birdex--widtev-dicsem-difnyd-batdun
```

The `pluto-identity` crate includes a port of `++co:rear` from Hoon for formatting
and `++po` for the syllable tables.

## Key File

```toml
# ~/.pluto/identity.toml
version       = 1
private_key   = "0x..."   # ed25519 scalar, hex-encoded, 32 bytes
public_key    = "0x..."   # ed25519 compressed point, hex, 32 bytes
comet_p       = "~..."    # derived @p, stored for display only
nockchain_pub = "0x..."   # same pubkey, may diverge in future
created_at    = 1750000000
```

The private key is stored encrypted at rest (ChaCha20-Poly1305, key from passphrase
or system keychain). The `comet_p` field is redundant (derivable) but stored for
fast display.

## Sponsor Selection

Every comet has a sponsor galaxy (the galaxy that relays packets for it). In Urbit,
the sponsor is derived from the comet name:

```hoon
(sein:title comet-@p)  ::  = the star or galaxy sponsoring this ship
```

For a 128-bit comet, `(sein:title ...)` ultimately bottoms out at a galaxy (one of the
256 galaxies). The `pluto-ames` crate implements `sein` and uses it to select which
galaxy to register with at startup.

## Multiple Identities

A Pluto node is not limited to one keypair per installation, but the default is one.
Multiple identities complicate the UX significantly and are out of scope for v1.
