:type: log
:date: 2026-11-30
:author: phi

==========================================================================
Wave 2 Codex Purity, Frontmatter Folios & Book-Root Summaries (``v0.1.6``)
==========================================================================

Upgraded ``geometor/plato`` to ``v0.1.6`` on branch ``fix/wave2-purity-and-footer-folios`` to bring every Book Codex root and all 14 passage tracks into full compliance with the GEOMETOR Wave 2 purity and provenance standard.

Summary of Changes
------------------

* **Track Purity & Provenance Relocation**: Stripped repeated :person:`Benjamin Jowett <jowett>` translation banners and five inline Greek ``.. epigraph::`` boxes from primary English ``index.rst`` passage tracks, stripped repeated :person:`John Burnet <burnet>` bibliographic headers from ``greek.rst`` tracks, and relocated complete edition and Project Gutenberg / TLG witness metadata into a ``Textual Provenance`` section in each sibling ``notes.rst``. Updated ``src/geometor/plato/compile_codex.py`` to match.
* **Frontmatter ``:folios:`` Migration**: Migrated all 266 inline ``.. folio::`` directives across all 28 English and Greek passage tracks into frontmatter ``:folios:`` via ``photon_platform.publish.folio_assemble.migrate_inline_folios_to_frontmatter``, preserving 100% of ``.. _stephanus-...:`` concordance anchors and resolving 100% of Stephanus folio links for bottom-bar ``nav.book-footer-folios`` navigation. Removed stray leading backslashes on ``republic/546b-d/``.
* **Book-Root ``summary.rst`` Synopses**: Authored concise scholarly ``summary.rst`` synopses for all five Codex roots (``meno``, ``theaetetus``, ``republic``, ``timaeus``, and ``foundations``) and wired ``Summary`` into each book root's ``:tracks:`` switcher and hidden toctree, clearing all five ``publish audit-book --strict`` advisories (``issues=0 | advisories=0``).
