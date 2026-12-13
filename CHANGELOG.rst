=========
Changelog
=========

All notable changes to this project will be documented in this file.

The format is based on `Keep a Changelog <https://keepachangelog.com/en/1.1.0/>`__,
and this project adheres to `Semantic Versioning <https://semver.org/spec/v2.0.0.html>`__.

[Unreleased]
============

[0.2.3] - 2026-12-13
====================

.. rubric:: Added

- Added ``make pages`` documentation portal assembly combining warning-gated Sphinx ``dirhtml`` output and ``crystal docs`` HTML under ``public/technical/api`` with ``html_copy_source = False`` and zero ``.rst``, ``.rst.txt``, or ``conf.py`` leakage, fulfilling ``[FUNC-008]`` and ``[TECH-008]``.
- Added Phase 3 specifications, ``ADR-003``, roadmap, and D2 diagrams under ``docs/``.

.. rubric:: Changed

- Pinned ``.gitlab-ci.yml`` to ``crystallang/crystal:1.22.3-alpine`` and updated the ``pages`` job to deploy compiled HTML via ``make pages``.
- Standardized ``GNUmakefile`` to GNU Coding Standards so default ``make`` runs build-only type-checking, separated ``check``/``test``, ``lint``, ``doc-check``, ``mostlyclean``, ``clean``, ``distclean``, and ``maintainer-clean``, and aligned ``docs/GNUmakefile`` to POSIX ``/bin/sh``.
- Updated ``shard.yml`` development dependencies to ``ameba ~> 1.7.0`` and ``flaw ~> 0.1.0``.

.. rubric:: Fixed

- Fixed ``bin/flaw`` build entrypoint in ``GNUmakefile`` from ``lib/flaw/src/cli.cr`` to ``lib/flaw/src/main.cr`` so SAST scanning executes instead of exiting silently.
- Fixed top-level nested ``module Crystal`` documentation in ``src/crystal-cbor-fido.cr`` so ``crystal docs`` emits ``Crystal::Cbor::Fido`` HTML API reference pages.

[0.2.2] - 2026-10-18
====================

.. rubric:: Added

- Implemented ``Crystal::Cbor::Fido::Serializable`` (``CBOR::Serializable``), ``@[CBOR::Field]``, and ``@[CBOR::Serializable::Options(strict: Bool = true)]`` in ``src/crystal-cbor-fido/serializable.cr`` for compile-time canonical CBOR struct/class serialization and deserialization with integer and string map keys, nested models, unconditional ``CanonicalError`` on duplicate keys, and top-level ``alias CBOR = Crystal::Cbor::Fido`` (``TASK-201``, ``TASK-202``, ``[FUNC-006]``, ``[TECH-006]``).
- Implemented bounded streaming ``IO`` codecs ``Encoder.encode(value, io : IO, max_depth : Int32 = MAX_DEPTH) : Nil`` and ``Decoder.decode(io : IO, max_depth : Int32 = MAX_DEPTH, max_bytes : UInt64 = 1_048_576_u64, eof_check : Bool = true) : Value`` backed by ``BoundedIO`` in ``src/crystal-cbor-fido/bounded_io.cr`` (``TASK-203``, ``[FUNC-007]``, ``[TECH-007]``).
- Added ``spec/serializable_spec.cr`` and ``spec/rfc8949_vectors_spec.cr`` verifying ``CBOR::Serializable``, bounded streaming ``IO``, and the RFC 8949 Appendix A diagnostic test vector suite across 57 passing specs (``TASK-204``, ``[FUNC-006]``, ``[FUNC-007]``, ``[TECH-005]``–``[TECH-007]``).
- Added Phase 2 (``v0.2.2``) functional and technical specifications ``[FUNC-006]``/``[TECH-006]`` and ``[FUNC-007]``/``[TECH-007]``, documented in ``ADR-002`` (``docs/adrs/2026-10-18-phase-2-serializable-and-streaming.rst``).
- Added dependency-tracked atomic roadmap tasks (``TASK-101`` through ``TASK-105`` and ``TASK-201`` through ``TASK-204``) with explicit ``Fulfills``, ``Blocked By``, ``Unblocks``, and ``Critical Path`` chains across ``docs/project/``.
- Added D2 architecture and roadmap diagrams (``docs/diagrams/architecture.d2``, ``docs/diagrams/roadmaps/roadmap.d2``, ``docs/diagrams/roadmaps/phase-1-mvp.d2``, ``docs/diagrams/roadmaps/phase-2-enhancement.d2``) and compiled SVG assets.
- Added visual branding assets ``assets/banner.svg`` and ``assets/icon.svg`` and aligned ``README.md`` and ``CONTRIBUTING.rst`` with the ``../init/lib`` standard.

[0.2.1] - 2026-10-18
====================

.. rubric:: Added

- Added full Sphinx documentation portal (``docs/conf.py``, ``docs/GNUmakefile``, ``docs/index.rst``) alongside compiler-generated Crystal API documentation in ``docs/technical/api``.
- Added modular business specifications (``docs/business/``), functional specifications (``docs/functional/``), technical specifications (``docs/technical/``), Architecture Decision Records (``docs/adrs/``), phased roadmaps and audit logs (``docs/project/``), and user getting-started guides (``docs/user/``).
- Added ``LICENSE-DOCS`` (GFDL-1.3-or-later), root ``CODE_OF_HONOR.rst``, ``.crstlint.yaml``, and ``doc-check`` target running ``crstlint`` and ``rstcheck``.

.. rubric:: Changed

- Aligned ``GNUmakefile``, ``.gitignore``, ``.ameba.yml``, ``.editorconfig``, ``CONTRIBUTING.rst``, and ``README.md`` with the standard ``init/lib`` shard architecture.

[0.2.0] - 2026-10-18
====================

.. rubric:: Security

- Enforced strict canonical float decoding in ``Decoder``: rejected non-canonical ``Float16`` NaN bit patterns (``bits != 0x7e00``) and non-minimal ``Float32``/``Float64`` encodings when representable in a narrower IEEE 754 format.
- Added top-level trailing byte rejection in ``Crystal::Cbor::Fido.decode``.
- Added duplicate canonical map key detection in ``Encoder#encode`` after key serialization and sorting.
- Propagated nesting ``@depth`` into ``canonical_key_bytes`` in ``Encoder`` and ``Decoder`` to prevent depth-limit bypass via nested map keys.
- Enforced cumulative allocation budget tracking (``@total_allocated <= MAX_LEN``) across ``Decoder`` instances.

.. rubric:: Fixed

- Wrapped multi-byte ``IO`` reads in ``Decoder`` to convert ``IO::EOFError`` into ``CborError`` on truncated payloads.

.. rubric:: Changed

- Consolidated ``Encoder`` major-type and length header serialization into ``write_type_and_arg`` and wrote pre-encoded ``entry.key_bytes`` directly when encoding maps.
- Extracted ``Crystal::Cbor::Fido.compare_canonical_bytes`` and ``Crystal::Cbor::Fido.fits_in_float32_exactly?`` for shared use across ``Encoder`` and ``Decoder``.
- Updated Crystal version requirement to ``>= 1.21.0``, removed tracked ``shard.lock``, and hardened ``GNUmakefile``, ``.ameba.yml``, and ``.gitlab-ci.yml``.

[0.1.2] - 2026-09-19
====================

.. rubric:: Security

- Enforced RFC 8949 Section 4.2/CTAP2 Canonical CBOR integer encoding (rejected non-minimal lengths on decode).
- Enforced strict canonical map key ordering (shorter length first, then bytewise lexicographical) and O(1) duplicate key rejection on decode.
- Added strict UTF-8 byte validation for decoded text strings.
- Rejected unassigned simple values and forbidden undefined (23) values per CTAP2 specifications.

.. rubric:: Fixed

- Corrected Float16 subnormal math bug (corrected shifting power from 2^-22 to exact 2^-24).
- Implemented true IEEE 754 round-to-nearest-even with guard and sticky bit logic in Float16 encoder.

.. rubric:: Added

- Added full 64-bit unsigned scalar integer support (``UInt64``).
- Purged dead SipHash code and unused dependencies.

.. rubric:: Refactored

- Modularized 584-line monolith into submodules under 185 lines (``types.cr``, ``float16.cr``, ``encoder.cr``, and ``decoder.cr``).

[0.1.1] - 2026-08-13
====================

.. rubric:: Refactored

- Decomposed ``Float16.from_float64`` into modular helper methods (``encode_special``, ``encode_normalized``, ``encode_subnormal``), removing lint cyclomatic complexity suppression.

[0.1.0] - 2026-06-05
====================

.. rubric:: Added

- Initial orchestrated release of the architecture.
- Full TDD specifications with >80% code coverage.
- Code of Honor integration.
- FHS 3 compliant GNUmakefile.
- GitLab CI/CD Alpine pipeline.
