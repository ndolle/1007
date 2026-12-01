# Anthropic's AI breakthrough raises new questions about post-quantum cryptography

**1 December 2026 | Emerging Cyber Risk**

## Executive summary

On 30 November 2026, Anthropic announced a significant mathematical breakthrough achieved using its Claude AI models, raising questions about the long-term resilience of certain post-quantum cryptographic algorithms.

While the discovery poses no immediate practical threat, it demonstrates how AI could accelerate advances in cryptographic attacks.

## What did Anthropic achieve?

Claude did not break post-quantum cryptography. It discovered a new mathematical method that could enable sufficiently powerful quantum computers to solve some of the mathematical problems underpinning post-quantum cryptography more efficiently than previously thought possible.

Although the new method is only more efficient at much larger cryptographic problem sizes than those used today, it challenges an important assumption: **increasing cryptographic key sizes may not provide as much additional protection against quantum attacks as previously believed.**

The method remains computationally impractical today but opens a new avenue of research that could lead to more efficient attacks in the future.

Anthropic published four research papers, and an independent group of 21 cryptographic experts concluded that the findings do not constitute an immediate practical threat.

## Scope of the discovery

The discovery concerns the mathematical foundations of two post-quantum cryptography standards approved by NIST in 2024:

- **ML-KEM:** designed to protect the exchange of cryptographic keys, replacing traditional mechanisms based on RSA and Elliptic Curve Diffie–Hellman (ECDH).
- **ML-DSA:** designed to secure digital signatures and authentication, replacing traditional algorithms such as RSA, DSA and ECDSA.

Neither standard has been practically compromised.

**Symmetric encryption algorithms**, such as AES-128 and AES-256, typically used to protect data at rest (databases, files and backups) and data in transit (encrypted network communications), are unaffected by this discovery, as are cryptographic hash functions used to verify data integrity.

## Why does this matter for the Bank?

Quantum cryptographic risk has traditionally been driven by advances in quantum computing hardware. This discovery highlights an additional risk driver: AI's ability to accelerate mathematical discoveries that could weaken even quantum-resistant cryptography.

This could shorten the effective security lifetime of certain cryptographic algorithms and increase uncertainty surrounding existing quantum risk projections.

## Strategic implications and recommendations

There is no justification at this stage for delaying post-quantum cryptography migration. However, this development reinforces the need for a sustainable cryptographic resilience strategy, supported by:

- **Cryptographic visibility:** comprehensive inventory of cryptographic assets and dependencies.
- **Crypto-agility:** ability to rapidly replace vulnerable algorithms.
- **Cryptographic diversification:** avoiding excessive reliance on a single mathematical foundation.
- **Continuous intelligence:** monitoring scientific, technological and regulatory developments.
- **Dynamic risk assessment:** incorporating both AI and quantum advancements into risk scenarios.

The strategic objective should not simply be to become quantum-ready, but to ensure that the Bank can continuously adapt its cryptographic protections as threats evolve.

**Post-quantum readiness is a milestone. Cryptographic resilience is a permanent capability.**
