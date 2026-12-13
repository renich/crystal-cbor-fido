===============
Project Roadmap
===============

Overview
--------
This document tracks the sequenced phase milestones, atomic task dependency graphs, and bidirectional requirement traceability across ``[FUNC-001]`` through ``[FUNC-008]`` and ``[TECH-001]`` through ``[TECH-008]`` for ``crystal-cbor-fido``.

Macro Dependency Graph
----------------------

.. image:: ../diagrams/roadmaps/roadmap.svg
   :alt: Crystal CBOR FIDO Macro Roadmap Dependency Graph
   :align: center

Executive Phase Summary
-----------------------

.. list-table::
   :widths: 22 18 28 32
   :header-rows: 1

   * - Phase
     - Target Version
     - Status
     - Fulfilled Specifications
   * - :doc:`roadmaps/phase-1-mvp`
     - ``v0.2.1``
     - Completed
     - ``[FUNC-001]``..``[FUNC-005]``, ``[TECH-001]``..``[TECH-005]``
   * - :doc:`roadmaps/phase-2-enhancement`
     - ``v0.2.2``
     - Completed
     - ``[FUNC-006]``, ``[FUNC-007]``, ``[TECH-005]``..``[TECH-007]``
   * - :doc:`roadmaps/phase-3-hardening`
     - ``v0.2.3``
     - Planned ``[ ]``
     - ``[FUNC-008]``, ``[TECH-008]``

.. toctree::
   :maxdepth: 1
   :caption: Roadmap Phases

   roadmaps/phase-1-mvp
   roadmaps/phase-2-enhancement
   roadmaps/phase-3-hardening
   audits/index
