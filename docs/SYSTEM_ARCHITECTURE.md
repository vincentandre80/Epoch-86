# System Architecture

## Scope
This document provides a public, high-level architecture overview. It does not disclose private source code, internal implementation details, credentials, infrastructure secrets, or proprietary emulator integration.

## Product-level view
EPOCH-86 combines two product environments:
```text
EPOCH-86
├── Browser-based application experience
│   ├── DOS/x86 environment
│   │   └── DOS/x86 emulation integration
│   └── Pycraft environment
│       └── Original interactive-world systems
└── Public documentation and release information
```
This is a conceptual product map, not a verified deployment or runtime topology.

## Components to document
| Component | Public description | Verification needed |
|---|---|---|
| Browser application | User-facing application | Framework, supported browsers, entry points |
| DOS/x86 integration | Emulated retro-computing environment | Emulator/library, version, configuration, supported features |
| Pycraft | Original interactive world | Rendering/runtime systems, controls, persistence |
| File handling | User file workflow, if any | Formats, limits, storage, retention, security |
| Backend/services | Services used by the application, if any | Service purpose, data flow, security boundaries |

## Data flow
Add a verified diagram showing how browser components, emulator integration, Pycraft, storage, and any backend services communicate. Do not infer a client/server architecture from the fact that the product runs in a browser.

## Security and privacy
Before documenting security properties, verify what data is processed and where it is stored; authentication and authorization behavior; retention and deletion; third-party services and data disclosures; and handling of secrets and privileged operations. Do not claim encryption, isolation, sandboxing, privacy guarantees, or security certification without evidence.

## Private implementation boundary
The public repository should contain product-level documentation only. Keep application source, proprietary emulator integration, private development assets, credentials, signing material, and internal operational documentation in the private repository or approved secure systems.

## Updating this document
Every architecture statement should be traceable to the current implementation or an approved technical design. Label proposed architecture as planned and experimental architecture as experimental.
