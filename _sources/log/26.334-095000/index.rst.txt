:type: log
:date: 2026-11-30
:author: phi

===============================================================================
Wave 2 Codex Purity, Frontmatter Folios & Container Summaries (``v0.1.4``)
===============================================================================

Upgraded ``geometor/aristotle`` to ``v0.1.4`` on branch ``fix/wave2-purity-and-footer-folios`` to bring all 5 Book Codex roots, 22 intermediate containers, and 54 chapter tracks into full compliance with the GEOMETOR Wave 2 purity and provenance standard.

Summary of Changes
------------------

* **Track Purity & Provenance Relocation**: Stripped all 54 repeated Oxford Translation translator headers from primary English ``index.rst`` chapter tracks, relocated full translator and Bekker/Ross critical witness metadata into a ``V. Textual Provenance`` section in each sibling ``notes.rst``, corrected an excerpt draft typo on ``metaphysica/book_e/index.rst``, and updated ``src/geometor/aristotle/compile_codex.py`` to emit pure primary tracks with frontmatter ``:folios:``.
* **Frontmatter ``:folios:`` Migration**: Migrated all 292 inline ``.. folio::`` directives across 108 English and Greek chapter tracks into frontmatter ``:folios:`` via ``photon_platform.publish.folio_assemble.migrate_inline_folios_to_frontmatter`` with zero boundary-merge regressions, preserving 100% of ``.. _bekker-...:`` concordance anchors and resolving 100% of Bekker folio links for bottom-bar ``nav.book-footer-folios`` navigation.
* **Complete Book & Container ``summary.rst`` Coverage**: Authored concise scholarly ``summary.rst`` synopses for all 27 missing Book Codex roots and intermediate book/treatise containers across *Posterior Analytics*, *Organon*, *Physics & On the Heavens*, *On the Soul*, and *Metaphysics*, wiring ``Summary`` into all five book-root track switchers and clearing all 27 ``publish audit-book --strict`` advisories (``issues=0 | advisories=0``).
