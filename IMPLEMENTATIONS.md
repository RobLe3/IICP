# Official IICP repositories

This index is generated from `ecosystem/repositories.json`. Repositories are
independently versioned; they are logical members of the IICP ecosystem, not
Git submodules. Private operations, website and development-method sources are
not public build, conformance or governance dependencies.

| Component | Authority | Language | Visibility | Lifecycle | Release |
|---|---|---|---|---|---|
| [IICP](https://github.com/RobLe3/IICP) | normative protocol, registries and reviewed research | specification | public | active | 1.10.17 |
| [iicp-directory-php](https://github.com/RobLe3/iicp-directory-php) | PHP reference directory implementation and current Genesis Seed code line | php | public | active | 1.10.93 |
| [iicp-directory-rust](https://github.com/RobLe3/iicp-directory-rust) | pre-1.0 Rust directory operator preview; not the production Genesis authority | rust | public | operator-preview | 0.1.15 |
| [iicp-client-python](https://github.com/RobLe3/iicp-client-python) | Python consumer and provider SDK | python | public | active | 0.7.109 |
| [iicp-client-typescript](https://github.com/RobLe3/iicp-client-typescript) | TypeScript consumer and provider SDK | typescript | public | active | 0.7.109 |
| [iicp-client-rust](https://github.com/RobLe3/iicp-client-rust) | Rust consumer and provider SDK | rust | public | active | 0.7.109 |
| [iicp-web-node](https://github.com/RobLe3/iicp-web-node) | browser-native IICP consumer and provider implementation | typescript | public | experimental | 0.2.6 |
| [iicp-management](https://github.com/RobLe3/iicp-management) | implementation-neutral management contracts, deterministic core and conformance material | rust | public | developer-preview | 0.11.0 |
| [iicp-qualification](https://github.com/RobLe3/iicp-qualification) | public qualification reporting and receipt derivatives; not an implementation or acceptance authority | Python | public | active | — |

## Governance boundary

The specification repository defines protocol semantics. Implementations may
propose changes but cannot silently redefine the protocol. Production access,
credentials, backups and operator data are not part of this public repository map.

The planned GitHub organization uses the free plan. No paid GitHub feature is a
conformance, build, publication or governance dependency.
