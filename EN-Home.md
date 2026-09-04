[English](EN-Home) · [한국어](KO-Home) · [日本語](JA-Home)

> Canonical source: the English Markdown documentation in the main repository.

# LiberaCrypt documentation

LiberaCrypt keeps the repository `README.md` intentionally short. The README is the project landing page; detailed usage, design rationale, security notes, optimization records, and benchmark interpretation live here.

## Languages

English is the canonical documentation. Korean and Japanese translations are maintained under [`docs/i18n/`](i18n/README.md) and are published to the GitHub Wiki with language-switch links. When a translated page is not available, the Wiki falls back to the corresponding English page.

## Start here

- [Building LiberaCrypt](EN-getting-started-building)
- [Integrating LiberaCrypt](EN-getting-started-integration)
- [API overview](EN-api-overview)
- [Algorithm selection](EN-api-algorithm-selection)
- [Algorithm families](EN-algorithms-overview)

## Design

- [Architecture](EN-design-architecture)
- [Portability](EN-design-portability)
- [Constant-time policy](EN-design-constant-time)

These documents describe engineering policy rather than the mathematical definitions of the underlying standards. In particular, portability and timing behavior are treated as implementation properties that must be reasoned about explicitly.

## Security

- [Security considerations](EN-security-security-considerations)
- [Legacy and compatibility algorithms](EN-security-legacy-algorithms)

Applications should read these notes before choosing an algorithm or using low-level primitives directly.

## Algorithms

- [Algorithm-family overview](EN-algorithms-overview)
- [Key derivation](EN-key-derivation)

The generated Doxygen reference is the source for function signatures, parameters, return values, and public declarations. The Markdown documentation explains how the pieces are intended to be used together.

## Optimization and benchmarks

- [Optimization index](EN-optimization-README)
- [Bignum optimization](EN-optimization-Bignum)
- [ECC optimization](EN-optimization-ECC)
- [Ed25519 optimization](EN-optimization-Ed25519)
- [ML-KEM optimization](EN-optimization-ML-KEM)
- [ML-KEM Barrett/Montgomery experiment](EN-optimization-ML-KEM-Barrett)
- [RSA optimization](EN-optimization-RSA)
- [Benchmark organization](EN-benchmarks-README)

Optimization documents record the baseline, the change, the validation constraints, and the reason the final implementation was selected. Raw benchmark programs remain under the repository-level `benchmarks/` directory.

## Development

- [Testing and validation](EN-development-testing)

Third-party provenance and license information remain in the repository-level `THIRD_PARTY_NOTICES.md` file.
