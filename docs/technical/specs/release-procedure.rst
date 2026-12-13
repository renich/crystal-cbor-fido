=========================================
Release Procedure and Versioning Playbook
=========================================

Overview
--------
This document defines the deterministic, repeatable release workflow for ``crystal-cbor-fido``. It enforces Semantic Versioning 2.0.0, Keep a Changelog 1.1.0 compliance, multi-file version alignment, local pre-push linting and portal verification, signed GPG Git tags, and automated GitLab CI verification on pinned Alpine Linux infrastructure.

Requirement Mapping
-------------------
Fulfills ``[FUNC-005]``, ``[FUNC-008]``.

Multi-File Version Alignment Checklist
--------------------------------------
Prior to tagging any release, the target version string, such as ``0.2.3``, must be updated in five locations across the codebase:

#. ``shard.yml``:

   .. code-block:: yaml

      version: 0.2.3

#. ``src/crystal-cbor-fido.cr``:

   .. code-block:: crystal

      VERSION = "0.2.3"

#. ``spec/crystal-cbor-fido_spec.cr``:

   .. code-block:: crystal

      Crystal::Cbor::Fido::VERSION.should eq("0.2.3")

#. ``docs/conf.py``:

   .. code-block:: python

      release = '0.2.3'

#. ``CHANGELOG.rst``:
   Promote items from ``[Unreleased]`` under a new version header using ``.. rubric::`` sections:

   .. code-block:: rst

      [0.2.3] - 2026-12-13
      ====================

      .. rubric:: Changed

      - Pin GitLab CI to crystallang/crystal:1.22.3-alpine and publish compiled Sphinx and Crystal API HTML via make pages.

Step-by-Step Release Execution Playbook
---------------------------------------

Step 1: Local Quality Assurance and Spec Verification
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Execute the build check, static analyzers, spec test suite, documentation linters, and rendered GitLab Pages portal assembly locally:

.. code-block:: bash

   make
   make lint
   make check
   make doc-check
   make pages

All specs must pass with 0 failures, 0 errors, 0 Ameba lint issues, 0 Flaw security findings, 0 ``crstlint`` warnings, 0 ``rstcheck`` warnings, 0 ``sphinx-build -W`` warnings, verified ``public/index.html`` and ``public/technical/api/index.html`` entrypoints, and 0 raw ``.rst`` or ``conf.py`` files under ``public/``.

Step 2: Commit Version Bump and Changelog Update
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Stage and commit version changes adhering to Conventional Commit standards:

.. code-block:: bash

   git add shard.yml src/crystal-cbor-fido.cr spec/crystal-cbor-fido_spec.cr docs/conf.py CHANGELOG.rst
   git commit -m "chore(release): bump version to v0.2.3"

Step 3: Create Signed Annotated Git Tag
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Create a GPG-signed Git tag for the release:

.. code-block:: bash

   git tag -s v0.2.3 -m "Release v0.2.3"

Step 4: Push Branch and Tags to GitLab
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Push the release commit and tag to the remote GitLab repository:

.. code-block:: bash

   git push origin master --tags

Step 5: Automated GitLab CI Verification
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Pushing to ``master`` and tagging ``v0.2.3`` triggers the GitLab CI pipeline in ``.gitlab-ci.yml`` per ``[TECH-008]``, executing format verification, Ameba, Flaw, and the full spec suite inside the pinned ``crystallang/crystal:1.22.3-alpine`` container image, followed by ``apk add --no-cache make py3-sphinx py3-sphinx_rtd_theme`` and ``make pages`` in the ``pages`` deployment job on ``master``.
