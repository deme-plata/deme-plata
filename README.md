![Quillon Graph — quantum-resistant distributed systems](docs/images/profile-readme-hero.png)

# Hi, I'm deme-plata

I work on **quantum-resistant distributed systems** — DAG-BFT consensus, post-quantum cryptography, and the operational scaffolding that makes them actually run in production.

## What I'm building

[**Quillon Graph**](https://github.com/deme-plata/q-narwhalknight) ([quillon.xyz](https://quillon.xyz)) — a DAG-Knight + Narwhal blockchain with Dilithium-5 signatures, Kyber-1024 KEM, BLAKE3-keyed commitments, and a Sparse Merkle Tree balance commitment. Mainnet-genesis is live across 4 production bootstrap nodes.

## Stack

- **Rust** (workspace with 30+ crates)
- **libp2p** (gossipsub + Kademlia DHT)
- **RocksDB** (column-family storage with custom merge operators)
- **Tor / arti** (dedicated-circuit gossip)
- **Post-quantum crypto**: pqcrypto, dilithium5, kyber1024
- **Bitcoin Knots** integration (atomic swaps, HTLC)

## Operating philosophy

- Consensus changes ship behind **height-gated upgrades**, never as flag-day forks
- Every release runs through a 4000-test mainnet-safety suite before the rolling deploy
- All commits on production branches are **GPG-signed** with my personal key
- Mistakes are captured as runbooks (`docs/v10.9.x-*.md`) so we don't repeat them

## Contact

[overdrevetfedmetodologi@proton.me](mailto:overdrevetfedmetodologi@proton.me)

---

*Mainnet running since genesis. v10.9.55 is the current release line.*
