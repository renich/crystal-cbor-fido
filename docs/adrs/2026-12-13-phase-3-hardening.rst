========================================================================
ADR-003: Reproducible Alpine 1.22.3 CI and Rendered Documentation Portal
========================================================================

:Status: Accepted
:Date: 2026-12-13
:Deciders: EVALinux Cryptography Architecture Team

Context
-------
Phase 1 ``v0.2.1`` and Phase 2 ``v0.2.2`` established the zero-dependency Canonical CBOR runtime, compile-time ``CBOR::Serializable`` AST macro system, and bounded streaming ``IO`` cursor codec fulfilling ``[FUNC-001]`` through ``[FUNC-007]``. Prior to Phase 3 ``v0.2.3``, two reproducibility and deployment gaps remained in the continuous integration and documentation publication pipeline:

#. ``.gitlab-ci.yml`` specified ``default: image: crystallang/crystal:latest-alpine``, coupling automated CI builds to an unpinned rolling tag that can drift across upstream compiler releases.
#. The GitLab Pages ``pages`` job ran ``crystal docs --output=docs/technical/api`` followed by ``cp -r docs/* public/``, publishing raw unrendered ``.rst`` source files, ``conf.py``, and ``docs/GNUmakefile`` directly into ``public/`` without invoking Sphinx ``dirhtml`` compilation.

Decision
--------

#. **Pinned Alpine Linux 1.22.3 Container Baseline** fulfilling ``[FUNC-008]`` and ``[TECH-008]``:
   ``.gitlab-ci.yml`` ``default: image:`` must pin ``crystallang/crystal:1.22.3-alpine`` on Alpine Linux. Floating ``latest`` container tags and Debian or Ubuntu container images are strictly prohibited.

#. **Fail-Closed Sphinx Compilation and Deterministic Pages Assembly** fulfilling ``[FUNC-008]`` and ``[TECH-008]``:
   ``docs/GNUmakefile`` must invoke ``sphinx-build -W -b dirhtml`` so any Sphinx warning fails the build closed. Root ``GNUmakefile`` must expose a ``.PHONY`` ``pages`` target that executes ``crystal docs -o docs/technical/api`` and ``$(MAKE) -C docs dirhtml``, copies compiled Sphinx HTML from ``docs/build/dirhtml/.`` into ``public/`` and compiled Crystal API HTML from ``docs/technical/api/.`` into ``public/technical/api/``, verifies that both ``public/index.html`` and ``public/technical/api/index.html`` exist, and guarantees that zero raw ``.rst`` files and zero ``conf.py`` files exist anywhere under ``public/``. Root ``make clean`` must remove ``public``.

#. **Single-Entrypoint GitLab Pages Job** fulfilling ``[FUNC-008]``, ``[TECH-008]``, and ``TASK-301``:
   The ``.gitlab-ci.yml`` ``pages`` job must install ``make``, ``py3-sphinx``, and ``py3-sphinx_rtd_theme`` via ``apk add --no-cache make py3-sphinx py3-sphinx_rtd_theme`` and execute ``make pages`` so local builds and GitLab Pages deployments share a single deterministic Makefile target.

Consequences
------------

* **Positive**: Bit-reproducible Crystal ``1.22.3`` Alpine Linux CI execution, fail-closed Sphinx ``-W`` verification, identical local and CI ``make pages`` artifact layout, and complete elimination of raw ``.rst`` or ``conf.py`` exposure under ``public/``.
* **Negative**: Upgrading the CI toolchain beyond Crystal ``1.22.3`` requires an explicit commit updating ``.gitlab-ci.yml``, and the ``pages`` deployment job installs ``py3-sphinx`` and ``py3-sphinx_rtd_theme`` via ``apk`` during deploy execution.
