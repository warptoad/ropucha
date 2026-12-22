# ropucha

open research on compliance proofs for private payments. ropucha is polish for toad and is a nod at [warptoad](https://warptoad.org).

the question we're trying to answer is whether two parties can exchange evidence about where funds come from, privately and voluntarily, with no registry or middleman sitting in between.

## status

very early. right now this file is all there is. notes, specs and prototypes will show up here as we write them and we're not going to wait until they're polished.

keep in mind that this is research, so nothing in this repo is a shipped feature.

## what we're looking at

- optional, peer-to-peer proof exchange
- recursive inheritance of financial provenance evidence
- time-aware exclusion proofs and evolving policies
- independent verification without centralized proof registries
- post-quantum security and resilience against AI-assisted financial surveillance

## where we start

the first paper we're building on is [Derecho: Privacy Pools with Proof-Carrying Disclosures](https://eprint.iacr.org/2023/273) by Josh Beal and Ben Fisch (ACM CCS 2024). it uses proof-carrying data so that users can pass allowlist membership proofs along a privacy pool's transaction graph.

we'll add more papers here as we read them.

## relation to warptoad

ropucha was started by the people behind warptoad. warptoad works without it, since it will be an optional feature and you will never need anything from this repo to use the protocol.

## taking part

if you spot a flaw or have a question, open an issue. we'd like to hear criticism from anyone and that includes cryptographers, lawyers, institutions and regulators.

## licence

MIT
