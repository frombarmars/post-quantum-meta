# Post-Quantum Meta

A 20-week study plan for a blockchain engineer who already ships accounts, signatures, and clients, and wants to be the person who can design the migration.

Written 8 December 2026 for someone working on Ethereum (Solidity), Sui (Move), and trading accounts that use Ethereum-style keys. Eight hours a week. About 160 hours. The point of the plan is judgment: which scheme goes in which role, what the bytes cost, and how existing coins move without a new seed phrase and without revealing a key that is still hidden.

Re-check every date in [Status on 8 December 2026](#status-on-8-december-2026) against the primary post before you repeat it. This field moved every week through late 2026.

## What you can do when you finish

1. Take an address on Ethereum, Bitcoin, or Sui and say whether a cryptographically relevant quantum computer steals it as soon as the machine exists, only after the next spend, or only if a hash falls.
2. Assign ML-DSA, SLH-DSA, or a stateful hash signature (XMSS / LMS) to a concrete role: user transaction, validator vote, firmware, high-value vault. Defend the assignment with size, verify time, and what happens if state is reused.
3. Read FIPS 204 and FIPS 205 the way you read an EIP: parameters, encodings, pre-hash, and the test vectors you must pass.
4. Write a migration for two populations that engineers keep treating as one: keys that are already on-chain, and keys that are still only a hash.
5. Put a number on capacity: transactions per block, gas or weight, and whether a hardware wallet can sign it in a time a human will wait for.
6. Keep four migrations separate: user signatures, consensus aggregation, data-availability commitments, and the TLS sessions your nodes already speak.
7. Leave a four-page brief a protocol team can schedule against.

## What to leave for later

A full lattice course, a new signature scheme, and Falcon as a recommendation. FIPS 206 (FN-DSA, the Falcon standard) had no public draft as of 6 December 2026. Chains shipping Falcon today are shipping the Round 3 submission. Learn the shape of Falcon in week 8 so you can read Algorand and Hedera. Do not tell a team to standardize on it until the PDF exists.

FHE is a different product. Lattice assumptions show up in both, and a Zama-style TFHE stack does not authorize a transaction. Week 12 exists so those two files stop sharing a folder in your head.

## How a week works

| Block | Hours | You produce |
| --- | ---: | --- |
| Primary source | 2.5 | Ten lines: what it specifies, what it refuses to specify, one number you will reuse |
| Lab | 4 | Code, a measurement table, or a traced transaction, under `notes/week-NN.md` |
| Teach-back | 1.5 | A paragraph a teammate could paste into a design doc |

The exit check is the bar. If it is true, the week is done. If it is not, stay. Notes go in `notes/week-NN.md`. Copy the template at the bottom.

Pace is 8 hours across the week, not one Saturday. The standards are dry on purpose. An hour a day of FIPS beats a single eight-hour sitting.

If you have ten weeks, do weeks 1, 2, 4, 5, 6, 7, 9, 10, and 14, then the capstone. Read the skipped weeks' exit checks and write the answer in five lines so the holes are visible.

## The four migrations

```mermaid
flowchart TB
  subgraph now ["Already moving in 2026"]
    D["Node links<br/>TLS, libp2p, SSH<br/>hybrid ML-KEM"]
  end
  subgraph yours ["Your job"]
    A["User transactions<br/>ECDSA, Ed25519, Schnorr"]
    B["Consensus<br/>BLS aggregation, votes, VRFs"]
    C["Data availability and proofs<br/>KZG, Groth16, PLONK"]
  end
  A --> Brief["Four-page migration brief"]
  B --> Brief
  C --> Brief
  D --> Brief
```

Browsers, Cloudflare, OpenSSL 3.5+, and OpenSSH 10 already do the link layer with hybrid ML-KEM (X25519MLKEM768 is the usual pair; RFC 10024, August 2026). That work does not protect a coin. A chain is stuck until user signatures, vote aggregation, and polynomial commitments move. Study them in that order. Shipping a PQ wallet onto a consensus layer that still aggregates BLS, or onto a rollup that still verifies Groth16, leaves a hole you should be able to point at.

## Facts worth memorizing

### Two algorithms, two failure modes

Shor's algorithm solves discrete log and factoring. secp256k1, Ed25519, BLS12-381, BN254, and RSA fall with it. A public key that has been published is a private key waiting on a large enough machine.

Grover's algorithm is a square-root search. It weakens hash preimages. It does not forge a signature from an address. A coin whose public key has never been published is a hash problem until the first spend publishes the key. Bitcoin P2PKH and P2WPKH, and an Ethereum account that has never sent a transaction, sit in this bucket. Bitcoin P2PK, every reused Bitcoin address, every Ethereum account with nonce greater than zero, and every Ethereum validator BLS key are already in the Shor bucket.

"Harvest now, decrypt later" is a confidentiality story. It hits TLS, encrypted mempools, and sealed backups, which is why key exchange moved first. Signatures are forge-later. The public key can be copied today and used when the machine exists. There is no ciphertext to decrypt. Migration lead time is the reason to start: hard forks, wallet releases, hardware, and users who will not read a blog post.

Stateful hash signatures (XMSS, LMS, NIST SP 800-208) collapse if the same state signs twice. They fit firmware and a validator whose counter is durable. They are a bad fit for a phone wallet that restores from a seed onto two devices.

### Sizes

On-chain cost is dominated by the public key (once, if you register it) and the signature (every transaction). Secret-key bytes matter for the secure element, not for the block. Figures below are the published standards, except Falcon, which is still the Round 3 submission.

| Scheme | Where it is written | Public key | Signature | What it is for |
| --- | --- | ---: | ---: | --- |
| ECDSA secp256k1 | The chains you ship | 33 B compressed | 64 B (plus a recovery id) | Baseline |
| Ed25519 | Sui, Solana, many others | 32 B | 64 B | Baseline |
| ML-DSA-44 | FIPS 204, category 2 | 1,312 B | 2,420 B | Smallest standardized lattice signature |
| ML-DSA-65 | FIPS 204, category 3 | 1,952 B | 3,309 B | The parameter Sui, NEAR, Stellar, and Android 17 converged on |
| ML-DSA-87 | FIPS 204, category 5 | 2,592 B | 4,627 B | CNSA 2.0 level |
| SLH-DSA-SHA2-128s | FIPS 205, category 1 | 32 B | 7,856 B | Small key, slow sign, smaller of the hash-based pair |
| SLH-DSA-SHA2-128f | FIPS 205, category 1 | 32 B | 17,088 B | Faster sign, larger signature |
| SLH-DSA-SHA2-256s | FIPS 205, category 5 | 64 B | 29,792 B | High category, painful on-chain |
| Falcon-512 | Round 3, not FIPS 206 | 897 B | ~666 B, variable | Smallest serious signature; standard not final |

SHAKE parameter sets of SLH-DSA match the SHA2 sizes. The `s` sets buy smaller signatures with slower signing. The `f` sets do the opposite. A hardware wallet that takes most of a minute to produce SLH-DSA-128s (Blockstream measured 52.85 seconds on a Jade Plus, 19 August 2026) is a product problem even when the verifier is fine.

ML-DSA verification is in the same band as ECDSA on a laptop. The pain is bytes, not CPU, until you are on a secure element or you are aggregating tens of thousands of consensus votes.

### Parameter choice is a risk decision

ML-DSA-44 is the cheap FIPS option and the one several EVM drafts start with (EIP-8051, the XRPL draft, BNB's BEP-736). ML-DSA-65 is where Sui, NEAR, Stellar's CAP-87, Polygon's planned precompile, and Android's Keystore landed. Sui's public reason for skipping 44 is margin: their 6 August 2026 post points at a July 2026 break of HAWK, a different signature candidate, and says the result does not transfer to ML-DSA. Read that post before you copy the conclusion. Category 3 is also what a lot of the non-chain world already deploys for related lattice schemes. Category 5 (ML-DSA-87) is what NSA CNSA 2.0 asks of national security systems.

Your job in week 6 is to pick one default for user transactions and write down the cost of being wrong.

## The twenty weeks

### Phase 0. Inventory (weeks 1–2)

You already know how accounts work. These two weeks attach a quantum footnote to addresses you can open in an explorer today.

#### Week 1. Which of your keys are already public

**Read**

- Ethereum's quantum-resistance page: [ethereum.org/roadmap/security/quantum-resistance](https://ethereum.org/roadmap/security/quantum-resistance/). Read it for the split between exposed keys and hash-hidden keys, and for the milestone table. Treat the milestones as a sketch, which the page itself says they are.
- The abstract and the migration section of [eprint 2026/352](https://eprint.iacr.org/2026/352), "Migrating Bitcoin and Ethereum Addresses to the Quantum Blockchain Era." Revealed-key assets and hidden-key assets want different proofs.

**Build**

Pick three live objects and fill a row for each:

| Object | Scheme today | Is the public key on-chain? | First action that publishes it | Who can move the funds after a Shor-class machine |
| --- | --- | --- | --- | --- |
| An Ethereum EOA you have sent from | | | | |
| An Ethereum address that has only received | | | | |
| A Sui address you control | | | | |
| Optional: a Bitcoin P2WPKH UTXO, spent and unspent | | | | |
| Optional: a Hyperliquid master key and an API / agent wallet | | | | |

For the trading row, write the blast radius separately. An agent key that can trade and cannot withdraw is a different loss than a master key. Look at the signature in the transaction payload. Do not trust the address encoding. On Ethereum the public key is recoverable from the ECDSA signature, which is why nonce greater than zero is enough.

**Exit check.** You can sort any account you are shown into "published key," "hash only," or "hash only until the next spend," and you can say which line of the transaction made it so.

#### Week 2. Draw your own stack, including the parts that are not user keys

**Read**

- NIST IR 8547, final, 27 October 2026: [nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf). Read the deprecation table and the signature table. Skip the federal procurement prose after you know the dates: quantum-vulnerable algorithms deprecated after 2030, disallowed after 2035; federal high-value assets do key establishment by the end of 2030 and signatures by the end of 2031.
- The blockchain section of the Hadamard tracker, last full review 6 December 2026: [hadamard.com/post-quantum-tracker](https://hadamard.com/post-quantum-tracker/). Use it as an index. Open the primary source before you believe a row.

**Build**

A one-page map of a system you actually run or study. Four boxes: user signatures, consensus or sequencer signatures, proof or DA commitments, node transport. Under each box write the algorithm, whether the public key is long-lived and public, and the document that would have to change (EIP, protocol config, wallet, HSM, bridge).

Include the bridge. A PQ L2 that withdraws through an ECDSA L1 is PQ until the exit.

If you start this week before 17 December 2026, leave one blank line for the All Core Devs decision on Hegotá scope. The Ethereum Foundation's frame-transaction work (EIP-8141) was the candidate headliner, and the 3 December 2026 call pointed at a fork focused on post-quantum work. Fill the line from the notes of that meeting, not from memory of this README.

**Exit check.** Someone can read your map and see which box fails first, and which box is already done because a library upgraded TLS.

### Phase 1. The minimum mathematics (weeks 3–5)

Enough to read the standards without nodding past the nouns. A reduction from Module-SIS is out of scope.

#### Week 3. Polynomials, not groups

**Read**

- FIPS 203, section 1 and the parameter table, as a picture of the object you will not implement: [NIST.FIPS.203.pdf](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf). You want the ring `Z_q[x]/(x^n + 1)`, the sizes of an encapsulation key, and the fact that this is a KEM.
- A short working explanation of the NTT. Any notes you trust are fine if they show a tiny transform by hand. The point of the NTT here is that Dilithium multiplies polynomials in it, and EIP-8051's ML-DSA-ETH variant stores the public polynomial already in that domain to skip work in the EVM.

**Build**

By hand, on paper: multiply two degree-3 polynomials modulo `x^4 + 1` and modulo a small prime. Then say, in one sentence, why a blockchain verifier cares. (The EVM has no cheap NTT. A precompile that assumes the key is already transformed is a different algorithm from the FIPS encoding.)

**Exit check.** You can explain to another engineer why ML-KEM shows up in their node logs and still has nothing to say about who owns an account.

#### Week 4. Why a lattice signature is hard to forge, at the level of an API

**Read**

- The CRYSTALS-Dilithium specification overview, sections that introduce Module-LWE and the Fiat-Shamir with aborts flow. The round-3 spec is enough: [pq-crystals.org/dilithium](https://pq-crystals.org/dilithium/). You are building a story, not a proof.
- FIPS 204's algorithm overview, once, without implementing it yet.

The story to be able to tell: the public key is a noisy linear relation. Signing produces a short vector that verifies under that relation. Rejection sampling throws away signatures that would leak the secret. Hashing the message into the challenge is what makes it a signature rather than an interactive proof. The randomness in signing is why "deterministic ECDSA" muscle memory is dangerous here. FIPS 204 signing is randomized. Hedged signing (randomness mixed with a secret and the message) is the implementation detail you want from a library so a broken RNG does not sign with zeros.

**Build**

A half-page glossary in your own words: LWE, Module-LWE, NTT, rejection sampling, hedging, pre-hash. Ten terms, two sentences each, no formulas copied unread.

**Exit check.** You can say why a Dilithium signature is large (it carries polynomials, not a pair of scalars) and why a second signature from the same key does not consume a one-time pad.

#### Week 5. Hash-based signatures, all the way to stateless

**Read**

- The SPHINCS+ paper's introductory sections, or the FIPS 205 overview if you would rather stay inside the standard: [NIST.FIPS.205.pdf](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf).
- NIST SP 800-208, just the parts that define XMSS and LMS state: [CSRC SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final).

Draw this ladder until you can redraw it from memory:

1. Lamport: a pair of preimages per bit, one-time.
2. Winternitz: hash chains so one value covers several bits, still one-time.
3. Merkle tree: many one-time keys under one root.
4. XMSS: a tree plus a counter. Lose the counter, or restore an old copy, and you have reused a one-time key.
5. SPHINCS+ / SLH-DSA: a hypertree of Merkle trees, few-time keys at the bottom, no counter. The signature carries the path. That is why the public key is 32 bytes and the signature is kilobytes.

**Build**

A Lamport signature of an 8-bit message with a toy 8-bit hash, on paper. Verify it. Then write the sentence: "SLH-DSA is this idea, with the authentication path in the signature, so the signer stores no index."

**Exit check.** You can explain why QRL launched with XMSS in 2018, why a hot wallet should not copy that design, and why Sui put SLH-DSA in a Move vault contract rather than in the account key.

### Phase 2. Read the standards like specs (weeks 6–8)

#### Week 6. FIPS 204, ML-DSA

**Read**

- FIPS 204 end to end, skipping the bit-packing annexes on the first pass and reading them on the second. Track three things: the parameter table, pure ML-DSA versus HashML-DSA, and the length of each encoding.
- EIP-8051: [eips.ethereum.org/EIPS/eip-8051](https://eips.ethereum.org/EIPS/eip-8051). A precompile for FIPS-compliant ML-DSA and for ML-DSA-ETH, which replaces SHAKE256 with a Keccak-based expander and expects `t1` in the NTT domain. Those two verifiers do not accept each other's signatures.

**Build**

Install [liboqs](https://github.com/open-quantum-safe/liboqs) and run its signature speed binary for ML-DSA-44, ML-DSA-65, and ML-DSA-87. Record version, CPU, keygen / sign / verify median, and the byte lengths from the API rather than from this README. Then produce one ML-DSA-65 signature over a message you choose and verify it. Save the public key, signature, and message as hex in your notes.

Optional second hour: the same call through Rust. The `ml-dsa` crate (RustCrypto) or liboqs's Rust bindings both qualify. Pin the version.

**Exit check.** Your notes contain measured lengths that match FIPS 204, a sentence on what HashML-DSA changes, and a sentence on why an ML-DSA-ETH precompile needs its own test vectors.

#### Week 7. FIPS 205, SLH-DSA, and the hardware constraint

**Read**

- FIPS 205 parameter table. Twelve sets: six sizes, SHA2 and SHAKE.
- Blockstream Research, 19 August 2026, "Are hardware wallets ready to produce post-quantum signatures?" Read it for the Jade numbers and for the point that verification being cheap does not make signing cheap on a secure element.
- Aptos AIP-137, which picks SLH-DSA-SHA2-128s as an optional account signature. Read the AIP for the size they accepted and the feature-flag status. As of early December 2026 the flag was on in devnet only.

**Build**

Time SLH-DSA-SHA2-128s and 128f locally with the same liboqs binary. Put them next to your week 6 ML-DSA-65 numbers. Then answer, for a phone wallet and for a server-side custody signer: which one can produce a signature inside one second, and which one would you still accept for a vault that moves once a month?

**Exit check.** You can choose between `s` and `f` for a stated signing frequency, and you can say why a 32-byte public key does not make SLH-DSA the default user scheme.

#### Week 8. The schemes you will be asked about and should not casually ship

**Read**

- Falcon round-3 specification, overview only, plus the NIST project page statement that FIPS 206 is still in development. As of the 28 September 2026 pqc-forum note, the FIPS 206 team was still revising the signing procedure. Sizes you quote must be labeled "Round 3."
- SP 800-208 state rules, reread with a wallet engineer hat. Write down the failure: backup restore, VM snapshot, two signers, crashed process that signed and did not persist.
- One production user of Falcon, so the scheme is concrete: Algorand's account writeup (native Falcon-1024 accounts on mainnet since the August 2026 v5.0.0 upgrade; consensus and the VRF stayed on elliptic curves). Or Hedera's 10 April 2026 roadmap, which waits on FIPS 206 and falls back to ML-DSA if the standard slips.

**Build**

A one-page "do not recommend yet" note with three rows: Falcon / FN-DSA, XMSS in a user wallet, a homegrown hash-based scheme. For each, the condition under which you would change your mind.

**Exit check.** You can tell a founder why "Falcon is smaller" is true of the bytes and incomplete as an engineering recommendation in December 2026.

### Phase 3. Constraints that only show up on a chain (weeks 9–12)

#### Week 9. Bytes per block

**Read**

- [arXiv:2510.09271](https://arxiv.org/html/2510.09271), "Assessing the Impact of Post-Quantum Digital Signature Algorithms on Blockchains." Read the discussion of size versus CPU. Their laptop verify times are a useful correction to the fear that PQ verify is slow. The size section is the part that changes a fee market.
- Ethereum calldata pricing you already know (16 gas per non-zero byte after EIP-2028) and Bitcoin's weight units. Use the current consensus rules, not this README, if a fork has moved them.

**Build**

A small program, in whatever language you will still run next month. Input: signature length, public-key length, whether the key is registered once or carried every time, block gas limit or block weight, and a fixed overhead for the rest of the transaction. Output: transactions per block for ECDSA, ML-DSA-44, ML-DSA-65, SLH-DSA-128s, SLH-DSA-128f.

Run it twice. Once the public key is in every transaction. Once it is in state and the transaction carries only the signature. The ratio is the argument for a key registry.

Write the gas just for carrying an ML-DSA-65 signature as calldata, assuming a worst case of all non-zero bytes, and label it as a lower bound that ignores verification.

**Exit check.** You have a table you would put in a design doc, with the script beside it, and you can say which of "verify CPU" and "bytes" dominates on Ethereum.

#### Week 10. Migration without stranding the quiet coins

**Read**

- eprint 2026/352 in full this time. The design split: hybrid authorization for revealed keys, and a STARK of an ownership relation for hidden keys so the legacy public key stays unpublished. Transparent STARKs are the post-quantum verifier. A Groth16 or PLONK wrap is only there so today's EVM can check something. Name that distinction out loud. It is the whole paper.
- Bitcoin BIP-360 (Pay-to-Merkle-Root) and BIP-361 (legacy signature sunset), both drafts in the BIPs repository as of mid-2026. Neither one installs a PQ signature. Read them so you can see what a chain looks like when it prepares an output type and a sunset before it picks an algorithm.

**Build**

A Foundry test, not a production wallet.

- Contract `RevealedRegistry`. An Ethereum account that has already sent a transaction signs, with ECDSA, a registration of an ML-DSA-65 public key. Later spends in the test are authorized by a mock verifier: the test supplies a boolean from your week 6 Rust or liboqs check, and the contract stores the key and a `spent` nonce. Measure gas to store 1,952 bytes.
- A markdown design, no code, for the hidden-key case. Follow 2026/352: what is proved, what is published, which verifier is PQ, which verifier is a temporary wrap. Stop before you implement a STARK.

**Exit check.** You can walk a teammate through both populations, and you can point at the line in the revealed-key flow where the ECDSA public key becomes public (it already was).

#### Week 11. Aggregation, or why consensus is a different project

**Read**

- The consensus section of the Ethereum quantum-resistance page again, now that ML-DSA sizes are in your head. BLS aggregates. ML-DSA does not. A beacon chain that puts a 3 KB signature in every attestation does not survive its own validator set.
- One shipped experiment that faces this: Tezos Quantumnet (24 September 2026) replaced BLS attestations with XMSS aggregated by a post-quantum STARK, and replaced KZG in the data-availability layer with ZODA. It is a testnet, not a pattern to copy blindly. It is a pattern to notice: the vote scheme and the DA scheme moved together.
- EIP-8141, frame transactions: [eips.ethereum.org/EIPS/eip-8141](https://eips.ethereum.org/EIPS/eip-8141). Read the rationale sections on proof frames and leanSPHINCS, plus the security note on the signature limit. Frames are how an account stops being "an ECDSA key" and becomes "a verifier contract." That is signature agility for the execution layer. It does not aggregate consensus votes.

**Build**

A back-of-the-envelope for one consensus design you know. Example: Ethereum attestation, or a sequencer signature on an OP Stack chain, or a Sui checkpoint signature. Number of signatures per unit time, times ML-DSA-65 bytes, versus the bandwidth you actually have. Then one paragraph: the aggregation strategy you would demand before switching that role off elliptic curves. "A STARK over hash-based one-time signatures" is a legal answer. "Just use ML-DSA" is not, if the envelope blew up.

**Exit check.** You can say, for a specific chain, which of execution accounts and consensus votes is the long pole, and why.

#### Week 12. Proofs, bridges, and the FHE mix-up

**Read**

- The Starknet post on what is and is not post-quantum (StarkWare, 19 November 2026). Hash-based proofs are in a different bucket from ECDSA accounts on that same chain. An experimental Falcon-512 account on mainnet is not "the chain is PQ."
- Whatever you have locally on Zama or TFHE, only long enough to label it. FHE lets someone compute on ciphertext. It is not an authorization scheme. Its lattices are related technology and a separate review.

**Build**

A table of proof systems you depend on, even indirectly through bridges:

| System | Assumption that Shor breaks | Hash-only fallback you know of | What you would tell the bridge team |
| --- | --- | --- | --- |
| KZG blob commitments | | | |
| Groth16 | | | |
| PLONK + KZG | | | |
| STARKs | | | |

**Exit check.** You can look at a rollup and separate "the proof is hash-based" from "the sequencer key, the upgrade key, and the L1 bridge are ECDSA."

### Phase 4. Protocols you already work on (weeks 13–15)

These three weeks are the reason the plan is shaped this way. Read the current docs first. The December 2026 notes below are a starting map, and several of them were still moving when this file was written.

#### Week 13. Ethereum execution

**Read**

- EIP-8051 and EIP-8141, the parts you only skimmed.
- The Ethereum Foundation posts linked from the quantum-resistance page, including the 23 November 2026 note on a first post-quantum consensus devnet and the December 2029 L1 target. Targets are not fork dates. The Foundation said it would review the 2029 timeline in January 2027.
- Optimism's 14 January 2026 roadmap (ECDSA EOAs deprecated on a ten-year horizon, smart accounts as the destination) and Base's 4 December 2026 note (signature support targeted for Q1 2027, scheme still to be specified). Read one of them so L2 does not feel like "wait for L1." An L2 can verify a PQ signature in a contract account years before the L1 validator set moves. It still settles to L1.

**Build**

A short EIP-style note, two pages, for a chain you could actually open a pull request against. Title it yourself. Suggested contents: which parameter set, precompile versus contract verifier, how an existing EOA registers, what happens to ERC-1271 and 7702 delegation, and which test vector (FIPS or the ETH variant) CI will lock. No new opcode required in the note. Pick from the designs you already built in week 10.

**Exit check.** A teammate can implement from the note without asking you which encoding you meant.

#### Week 14. Sui, because the scheme is already on testnet

**Read**

- [Making Sui Quantum Ready](https://www.sui.io/blog/making-sui-quantum-ready), 6 August 2026, updated 3 December 2026.
- Mysten Labs, "From the cryptographer's desk: how we chose Sui's post-quantum signature schemes," 18 August 2026.
- The protocol config and release notes in `MystenLabs/sui`: ML-DSA-65 account signatures on testnet in protocol version 143, and the merged change that turns `mldsa65_auth` on for mainnet at protocol version 145. Confirm whether 145 is active before you describe mainnet as live. The Foundation post still said Q1 2027 for mainnet account auth, with timelines open during review.
- The enum and the verify path. Search the node for the signature scheme variant and the flag. Read the encoding. Sui's interesting claim, which you should check rather than trust, is that an ML-DSA-65 private key is a 32-byte seed derived from the existing recovery phrase on a new path, and that address aliases retarget authorization without moving assets.

**Build**

On testnet, if the flag is still on:

1. Make an Ed25519 account and an ML-DSA-65 account with the current SDK.
2. Record address format, public-key length, signature length on a real transaction, and the dry-run gas or computation cost.
3. If aliases are available to you, rotate and show that objects stayed put. If they are not, write the exact SDK gap.
4. Find the SLH-DSA vault work and say whether a Move contract can call it yet, or whether it is still a target (the post said H1 2027 for mainnet vaults).

**Exit check.** You have a transaction digest and a size table from a live network, or a precise description of what blocked you, and you can explain why Sui's seed story is a migration advantage most ECDSA chains do not have.

#### Week 15. A trading stack, plus the chains that chose differently

**Read**

- Your own client. For a Hyperliquid-style exchange, list master keys, agent or API wallets, and session keys. Note which keys are recoverable from which signatures, and which can withdraw.
- Two contrasting shipments, one afternoon total:
  - NEAR: ML-DSA-65 as an opt-in transaction signature on mainnet since the July 2026 2.13 upgrade (NEP-645). Validator keys were explicitly out of scope. Fireblocks published a 1 October 2026 note about rotating a funded mainnet account without changing the address. Read it as a custody case study.
  - Solana: Anza's 3 December 2026 plan. Phase 1 is a PQ key registry, targeted 31 March 2027. Phase 2 is Quantumglow, a hash-based replacement for validator votes. Nothing in the protocol was PQ on that date. A third-party Winternitz vault is not a protocol feature. Read it because the registry-then-votes order matches this study plan.

**Build**

A threat note for the trading stack, one page. Columns: key, can withdraw, public key exposed, user can rotate today, what you would register in a PQ key registry. End with the smallest change that reduces loss given a Shor-class machine and no protocol upgrade at all. Often that change is "stop reusing addresses whose keys are exposed, and stop giving agent keys more authority than the product needs." It is not a substitute for a new signature scheme. It is what you can do on Monday.

**Exit check.** You can brief a trading team for fifteen minutes without sliding into consensus design, and you can tell them which part is product and which part is a hard fork.

### Phase 5. Capstone (weeks 16–20)

Ship one artifact. The recommended pair, given the stacks above, is a Sui testnet report plus an Ethereum capacity-and-registry repo. Together they cover "I ran it" and "I can schedule it."

**Weeks 16–17. Sui report.** Turn the week 14 lab into something a stranger can run. SDK versions, protocol version, digests, sizes, a screenshot or CLI transcript of the alias rotation, and a list of what a wallet still lacks (hardware, multisig encoding, indexer display). Title it as notes, not as an announcement of mainnet readiness.

**Weeks 18–19. Ethereum repo.** Foundry project with the week 10 registry, the week 9 script, and CI that verifies one ML-DSA-65 test vector outside the EVM (Rust or a small liboqs program) and feeds the result to the contract test. Document, in the repo README, that on-chain verification is mocked until a precompile exists, and point at EIP-8051 for the real interface. Do not embed a from-scratch Solidity ML-DSA verifier. You will get the packing wrong, and the plan is about engineering judgment.

**Week 20. The brief.** Four pages, markdown, in `brief.md`.

1. Threat on the systems you touch, split by revealed key and hidden key.
2. Scheme choice for user transactions, with the size table from your measurements.
3. What you will not migrate in the same release: consensus aggregation, KZG, Falcon.
4. A sequence: registry, opt-in verification, wallet seed path, sunset condition. Dates are dependencies ("when the precompile ships"), not a fake roadmap.
5. Open questions you still cannot answer, each with the document that would answer it.

**Exit check.** The brief cites your measurements and your digests, not this study plan's tables. Someone who skipped the twenty weeks can still take the next action.

## Status on 8 December 2026

A snapshot so the plan has a ground floor. Primary sources win when they disagree with this table. Several rows were updated in the first week of December 2026.

| Piece | Standing | Read this next |
| --- | --- | --- |
| FIPS 203, 204, 205 | Final since 13 August 2024. Errata notes exist; no revision published | NIST CSRC PQC project |
| FIPS 206 FN-DSA (Falcon) | Selected 2022. No public draft as of early December 2026 | NIST PQC project page |
| HQC | Selected 11 March 2025 as a code-based backup KEM. Draft not out | NIST IR 8545, IR 8547 |
| NIST IR 8547 | Final 27 October 2026. Deprecate after 2030, disallow after 2035 | The PDF |
| Ethereum L1 | Not quantum-resistant. Target December 2029. First PQ consensus devnet reported 23 November 2026. Hegotá scope was due at All Core Devs on 17 December 2026 | ethereum.org quantum page, EIP-8141, EIP-8051 |
| Sui | ML-DSA-65 accounts on testnet (protocol 143). Mainnet flag merged for protocol 145, Foundation still saying Q1 2027 in the 3 December update. SLH-DSA vaults targeted H1 2027 | sui.io blog post |
| Bitcoin | BIP-360 and BIP-361 are drafts. No PQ signature, nothing activated | bitcoin/bips |
| NEAR | ML-DSA-65 opt-in on mainnet since July 2026. Validators out of scope | NEP-645 |
| Solana | Plan published 3 December 2026. Assets target 31 March 2027. Votes later | Anza, "Solana's Post-Quantum Path" |
| Algorand | Falcon-1024 accounts on mainnet since August 2026. Consensus still elliptic | Foundation roadmap |
| Your trading chain | Inventory it in week 15. Do not inherit a status from a tracker that does not list it | Your client |

Node transport is ahead of all of the above. Hybrid ML-KEM is default in current Chrome, Firefox, OpenSSL 3.5, and OpenSSH 10.0's key exchange. OpenSSH 10.6 added an experimental hybrid ML-DSA host-signature algorithm. Useful for your servers. Irrelevant to an exposed secp256k1 key.

## Source shelf

Standards and transition:

- [FIPS 203, ML-KEM](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf)
- [FIPS 204, ML-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf)
- [FIPS 205, SLH-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf)
- [NIST IR 8547](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) (27 October 2026)
- [NIST PQC project](https://csrc.nist.gov/projects/post-quantum-cryptography/)
- [SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final) (XMSS, LMS)

Chain documents named in the weeks above:

- [Ethereum quantum resistance](https://ethereum.org/roadmap/security/quantum-resistance/)
- [EIP-8051](https://eips.ethereum.org/EIPS/eip-8051), [EIP-8141](https://eips.ethereum.org/EIPS/eip-8141)
- [eprint 2026/352](https://eprint.iacr.org/2026/352)
- [Making Sui Quantum Ready](https://www.sui.io/blog/making-sui-quantum-ready)
- BIP-360 and BIP-361 in [bitcoin/bips](https://github.com/bitcoin/bips)
- [Hadamard tracker](https://hadamard.com/post-quantum-tracker/) as an index with dates, not as a primary source. The publisher ships an L2 (BB84); read the chain's own post before you quote a row.

Libraries for the labs:

- [liboqs](https://github.com/open-quantum-safe/liboqs)
- [pq-crystals/dilithium](https://github.com/pq-crystals/dilithium) reference
- RustCrypto `ml-dsa`, if you want signatures inside the same toolchain as a Foundry helper

When FIPS 206 is published, insert a week between 8 and 9 and re-decide the Falcon row. When Sui mainnet protocol 145 is actually active, correct week 14 rather than leaving this file stale.

## Weekly note template

```markdown
# Week NN — title

Source: (document, date, commit or version)
Ten lines: what it specifies / what it refuses / one number

Lab: (command or transaction digest)
Measurement:

Exit check: pass / fail
Paragraph I could send a teammate:

Open question:
```

## Progress

- [ ] Week 1 — published keys versus hashes
- [ ] Week 2 — four-box map of your stack
- [ ] Week 3 — polynomials and why ML-KEM is not a wallet
- [ ] Week 4 — lattice signature, as an API
- [ ] Week 5 — Lamport through SLH-DSA
- [ ] Week 6 — FIPS 204 measured
- [ ] Week 7 — FIPS 205 and a hardware budget
- [ ] Week 8 — Falcon, XMSS, and what you will not ship
- [ ] Week 9 — transactions per block
- [ ] Week 10 — revealed-key registry, hidden-key design
- [ ] Week 11 — consensus bandwidth
- [ ] Week 12 — proofs and bridges
- [ ] Week 13 — Ethereum note a teammate can build
- [ ] Week 14 — Sui testnet transaction
- [ ] Week 15 — trading-key threat note
- [ ] Weeks 16–17 — Sui report
- [ ] Weeks 18–19 — Ethereum repo
- [ ] Week 20 — four-page brief
