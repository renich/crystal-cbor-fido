# Agent Architecture & Maintenance Knowledge

This repository was co-developed and orchestrated by the Google Antigravity Agent Orchestrator and Rénich Bon Ćirić. 
This document serves as a persistent memory and maintenance guide for the project, detailing the architecture, design decisions, and strict protocols established during development.

## Project Domain: CBOR Encoding/Decoding for FIDO protocols

### Domain-Specific Knowledge
- Memory-safe parsing of CBOR streams using strict boundary limits to prevent buffer overflows.
- Deterministic byte-array representations to comply with FIDO/WebAuthn assertions.

## Maintenance Protocols

To ensure the codebase remains exemplary, any future modifications or agent orchestrations MUST adhere to the following established knowledge:

### 1. Build & Dependencies
- **System Libraries**: Zero runtime C library dependencies; linter builds link against PCRE2 and LibYAML.
  - **Fedora/RHEL**: Requires `crystal` and `shards`.
  - **Alpine CI/CD**: Requires `apk add --no-cache make bash git pcre2-dev yaml-dev yaml-static py3-sphinx py3-sphinx_rtd_theme`.
- **Build System**: The project uses a GNU Coding Standards `GNUmakefile`: `make` builds and type-checks sources only, `make check` runs the spec suite, `make lint` runs static analyzers, `make doc-check` validates `.rst` files, `make docs` and `make pages` render documentation, and `make install` honors `DESTDIR` and `docdir`.
- **Deployment**: The `make install` target follows GNU and FHS 3 conventions, defaulting to `/usr/local/share/doc/crystal-cbor-fido`.

### 2. Testing & Quality Assurance
- **TDD Requirement**: Code MUST be written alongside functional tests.
- **Coverage**: Total coverage must remain strictly `> 80%`.
- **Environment**: Tests should be capable of running identically on local Fedora environments and Alpine CI containers.

### 3. Linting & Formatting
- **No Suppressions**: We do not suppress linter errors. There should be absolutely no `# ameba:disable` or `# flaw:disable` comments anywhere in the codebase.
- **Line Length**: The `Layout/LineLength` in `.ameba.yml` is explicitly configured to `132` characters.
- **Formatting**: Always execute `crystal tool format .` and `bin/ameba --fix --all` before committing.
- **Security**: The `flaw` binary is used for static application security testing. Fix vulnerabilities rather than silencing them.

### 4. Continuous Integration
- **GitLab Pipeline**: `.gitlab-ci.yml` pins `crystallang/crystal:1.22.3-alpine` and executes `make all lint check doc-check` in `test` and `make pages` in `pages`.
- **Documentation**: Sphinx `dirhtml` and Crystal API documentation are compiled and deployed via GitLab Pages on the `master` branch.
- **No GitHub Actions**: Do not add GitHub Actions workflows or a `.github/` directory.

### 5. AI Agent Roles Used
For historical context or future orchestration, the following roles were defined during genesis:
- **Lead Dev**: Architected TDD specs and interface boundaries.
- **Junior Dev**: Implemented specifications to pass tests.
- **QA Engineer**: Pushed coverage >80% via adversarial edge-case testing.
- **Documentator**: Maintained `docs/technical/` files.

## Code of Honor
The entire AI orchestration pipeline and generated codebase is completely bound to and respects the [Code of Honor](docs/technical/CODE_OF_HONOR.rst) drafted by Rénich Bon Ćirić. Any future agents interacting with this repository MUST digest and adhere to it.

## Disclosures
- **Co-developed-by**: Gemini AI <renich+gemini@woralelandia.com>
- **Signed-off-by**: Rénich Bon Ćirić <renich@woralelandia.com>
