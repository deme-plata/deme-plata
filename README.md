![Quillon Graph — quantum-resistant distributed systems](docs/images/profile-readme-hero.png)

# Viktor (@viktorakademe)

**Lead Architect of Quillon Graph** (formerly QuantumDAGKnight / Plata)

I'm the lead architect behind [Quillon Graph](https://github.com/deme-plata/q-narwhalknight) — a quantum-resistant blockchain that implements a novel DAG-Knight BFT consensus over a Narwhal mempool, secured by post-quantum primitives (Dilithium-5 + Kyber-1024) and BLAKE3-keyed commitments over a Sparse Merkle Tree balance state.

Mainnet-genesis is live at **[quillon.xyz](https://quillon.xyz)** across 4 production bootstrap nodes.

## ⚡ New: ZenTorrent

<a href="https://github.com/deme-plata/zentorrent"><img src="https://raw.githubusercontent.com/deme-plata/zentorrent/master/docs/swarm.gif" alt="ZenTorrent: a BitTorrent swarm rendered in three.js" width="100%"></a>

**[ZenTorrent](https://github.com/deme-plata/zentorrent)**: a fast, ad-free desktop BitTorrent client in Rust (egui + librqbit).
A faceted sidebar (status · tracker with your ratio per tracker · labels, drag & drop), private-tracker log-in, RSS/Torznab auto-download,
a lifetime ratio ledger and Ed25519-signed self-updates. Built with [Flux](https://github.com/deme-plata/flux).
**[Source](https://github.com/deme-plata/zentorrent)** · **[Live 3D swarm](https://deme-plata.github.io/zentorrent/)**

## What I'm building

- **Consensus** — DAG-Knight with VDF-based anchor election and a Bracha-style reliable-broadcast Narwhal layer
- **Post-quantum cryptography** — Dilithium-5 signatures, Kyber-1024 KEM, BLAKE3-keyed hashing throughout
- **State commitments** — Sparse Merkle Tree (BalanceRootV2), height-gated activation at block 20,000,000
- **Anonymity** — Triple-layer: libp2p Noise + Tor circuits + onion services
- **Bitcoin bridge** — HTLC-based atomic swaps with Bitcoin Knots integration (in audit; v10.9.55 gates the endpoints by default)
- **Operational hardening** — WireGuard mesh design between bootstrap nodes (v10.9.56)

## Stack

Rust (30+ crate workspace) · libp2p (gossipsub + Kademlia) · RocksDB · arti/Tor · pqcrypto · slint (native wallet) · React (web wallet)

## Operating philosophy

- Consensus changes ship behind **height-gated upgrades**, never as flag-day forks
- Every release runs through a 4000-test mainnet-safety suite before the rolling deploy
- All commits on production branches are **GPG-signed** with my personal key
- Mistakes are captured as runbooks (`docs/v10.9.x-*.md`) so we don't repeat them

## Contact

- **Email**: [overdrevetfedmetodologi@proton.me](mailto:overdrevetfedmetodologi@proton.me)
- **Handle**: @viktorakademe

---

*Mainnet running since genesis. v10.9.55 is the current release line.*
