EvoBTC



EvoBTC is an open source protocol specification for a successor to Bitcoin. It removes energy intensive Proof of Work mining, incorporating Proof of Participation with Bonded Validators. It settles transactions in two second blocks with two thirds finality, and uses NIST standardized post quantum cryptography from Block 0 while running on standard consumer laptops.

There is no token sale, no premine, and no scheduled mainnet launch date. This repository hosts the protocol specification, economic parameters, and reference architecture for open review by cryptographers, protocol engineers, and node operators.

Architecture Overview

EvoBTC separates transaction ordering from block verification so residential broadband nodes can participate without hardware bottlenecks, averaging around 1.2 megabits per second sustained bandwidth.

Workers run on standard computers to order mempool transactions, execute state changes within 250 millisecond deterministic bounds, and assemble proposed blocks. They post a dynamic bond scaled to 10 times rolling average fees and earn 100 percent of user transaction fees.

Validators post a Dynamic Target Participation Bond of approximately 0.02 percent of circulating supply to join the validator pool. Up to 1,000 Validators are selected at random per epoch. For every two second slot, a random committee of 100 Validators re executes the block and broadcasts an ML DSA 44 signature.

Two Thirds Finality occurs the moment 67 of the 100 committee signatures are aggregated. If network jitter delays propagation, a soft timeout extends the window to 4 seconds before deterministic backup leaders take over.

VDF Hardened Randomness derives epoch leader and committee schedules from a SHA 3 commit reveal scheme passed through a sequential hash Verifiable Delay Function, neutralizing last revealer seed manipulation without elliptic curve VRFs.

Cryptographic and Node Stack

Every signature and peer connection is quantum resistant from Block 0 and tagged with an algorithm identifier for crypto agility.

Core Node. Written in Rust for the consensus engine, mempool, and state machine.

Networking. Uses libp2p with gossipsub and QUIC, alongside Reed Solomon erasure coded block broadcast.

Transport Encryption. Hybrid X25519 and ML KEM key exchange for peer to peer links.

Account and Vote Signatures. ML DSA 44 under FIPS 204, using 1,312 byte public keys and 2,420 byte signatures.

Cold Storage and Governance. SLH DSA under FIPS 205 stateless hash based signatures.

Randomness. SHA 3 commit reveal combined with a sequential hash delay targeting 30 seconds on ASICs.

State Storage. RocksDB backed by a sparse Merkle tree for state root verification.

Desktop Client. Tauri UI packaged as reproducible installers for Windows, macOS, and Linux, targeting a reference laptop with 8 GB RAM, an SSD, and wired internet.

Monetary Policy and Genesis Migration

Fair Genesis Snapshot. 100,000,000 genesis EvoBTC are claimable by Bitcoin holders at a 5 to 1 ratio, meaning 5 EvoBTC per 1 BTC, via a one way BIP 322 signed Merkle proof. No BTC moves, no cross chain bridge is needed, and zero coins go to founders.

Pre Genesis Bootstrapping. A 30 day pre genesis claim window populates the initial validator set before Block 0, paired with a 2 percent per entity or subnet cap during the first 10 epochs.

Two Year Claim Burn. Unclaimed coins, including lost BTC, are permanently burned after two years, closing the elliptic curve claim window ahead of practical quantum threats.

Disinflationary Issuance. Validators earn 1 EvoBTC per two second block, or roughly 15.77 million per year, halving every 10 years toward a supply cap of roughly 415 million coins.

Repository Files

WHITEPAPER. Full protocol overview, PoP BV technical specification, design rationale, and open questions.

Block Lifecycle Diagram. Visual diagram of the two second slot and two thirds committee finality flow.

Inflation Chart. Chart showing the ten year halving and disinflation curve.

Roadmap Diagram. Five phase gated roadmap from public review to mainnet.

How to Contribute

We are seeking critical review before freezing the specification for testnet implementation. You do not need to write Rust to contribute right now.

Cryptographic Review. Audit the ML DSA 44 committee bandwidth budget of roughly 240 KB per block, SLH DSA governance key flows, and sequential SHA 3 VDF calibration.

Economic Modeling. Stress test the Dynamic Target Participation Bond cadence every 5 epochs and Worker bond sizing at 10 times rolling fees.

Bitcoin Snapshot Tooling. Help design deterministic BIP 322 claim verification for Taproot, SegWit, and multisig or Lightning script outputs.

Open Questions. Review Section 7 of the whitepaper and open a GitHub Issue tagged with consensus, crypto, or economics to share feedback or propose parameter refinements.

License

All specifications, documentation, and code in this repository are dual licensed under MIT or Apache 2.0, at your option.