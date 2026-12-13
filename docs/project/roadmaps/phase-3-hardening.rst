==================
Phase 3: Hardening
==================

Timeline and Objectives
-----------------------
Harden continuous integration reproducibility and documentation portal delivery for ``crystal-cbor-fido`` in ``v0.2.3`` by pinning Alpine Linux Crystal ``1.22.3`` across GitLab CI, enforcing fail-closed Sphinx ``-W`` builds, and publishing exclusively compiled Sphinx and Crystal API HTML artifacts through a deterministic ``make pages`` target.

Phase 3 Dependency Graph
------------------------

.. image:: ../../diagrams/roadmaps/phase-3-hardening.svg
   :alt: Phase 3 Hardening Task Dependency Graph
   :align: center

Milestone 3.1: Reproducible CI and Rendered Documentation Portal
----------------------------------------------------------------

TASK-301: Pin Alpine 1.22.3 CI and Deterministic GitLab Pages Build
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Status**: Completed ``[x]``
* **Fulfills**: ``[FUNC-008]``, ``[TECH-008]``
* **Blocked By**: ``TASK-204``
* **Unblocks**: ``v0.2.3`` Release
* **Deliverable**: Pin ``.gitlab-ci.yml`` ``default: image:`` to ``crystallang/crystal:1.22.3-alpine`` on Alpine Linux while prohibiting floating ``latest`` tags and Debian or Ubuntu container images; configure ``sphinx-build -W -b dirhtml`` in ``docs/GNUmakefile``; expose a ``.PHONY`` ``pages`` target in root ``GNUmakefile`` that runs ``crystal docs -o docs/technical/api`` and ``$(MAKE) -C docs dirhtml``, copies compiled Sphinx HTML from ``docs/build/dirhtml/.`` into ``public/`` and compiled Crystal API HTML from ``docs/technical/api/.`` into ``public/technical/api/``, verifies ``public/index.html`` and ``public/technical/api/index.html`` exist, guarantees zero raw ``.rst`` files and zero ``conf.py`` files exist anywhere under ``public/``, and updates ``make clean`` to remove ``public``; and configure the ``.gitlab-ci.yml`` ``pages`` job to install ``make py3-sphinx py3-sphinx_rtd_theme`` via ``apk add --no-cache`` and execute ``make pages``.

Critical Path
-------------
The Phase 3 critical path follows a single atomic hardening chain gated on Phase 2 completion:

``TASK-204 -> TASK-301 -> v0.2.3 Release``
