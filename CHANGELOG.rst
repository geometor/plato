=========
changelog
=========

0.1.7 (2026-12-01)
------------------

- **changed**: Refine Book Codex collection navigation (removing contrived manual TOCs while preserving authentic historical printed tables of contents), enrich collection cards with curated plain-text ``:excerpt:`` descriptions and representative ``:card_image:`` graphics, and wire Euclid references to canonical ``geometor/euclid`` InterSphinx records via ``publish v0.11.0``.

0.1.6 (2026-11-30)
------------------

- Enforced Wave 2 track purity across all 14 primary passages: stripped repeated Benjamin Jowett translation headers, Burnet bibliographic banners, and inline Greek ``.. epigraph::`` boxes from primary reading tracks, relocating full edition provenance into sibling ``notes.rst`` files and updating ``geometor.plato.compile_codex`` to emit clean primary tracks.
- Migrated all 266 inline ``.. folio::`` directives across ``docsrc/`` into frontmatter ``:folios:`` via ``photon_platform.publish.folio_assemble.migrate_inline_folios_to_frontmatter`` for seamless prose and footer-bar Stephanus provenance navigation; removed stray leading backslashes on ``republic/546b-d/``.
- Authored concise scholarly ``summary.rst`` synopses for all five Book Codex roots (``meno``, ``theaetetus``, ``republic``, ``timaeus``, ``foundations``) and wired ``Summary`` into book-root track switchers, achieving ``issues=0 | advisories=0`` under ``publish audit-book --strict``.

0.1.5 (2026-11-15)
------------------

- Rebuilt codex documentation with ``photon-platform/publish`` ``v0.4.6`` so every inline ``.euclid-graphic`` SVG carries explicit ``viewBox`` pixel dimensions, per-diagram scoped ``<style>`` rules, and Nocturnal Codex dark/light theme parity.

0.1.4 (2026-11-15)
------------------

- Ensure canonical GEOMETOR ``logo.png`` and ``favicon.ico`` brand assets are provisioned in ``docsrc/_static/`` and rendered in site headers and browser tabs.

0.1.3 (2026-11-14)
------------------

- Standardized top-level ``About`` page (``docsrc/about/index.rst`` promoted to top header ``:order: 10``) with the three-pillar GEOMETOR semantic-extraction mission and archival provenance; retired ``docsrc/mission/`` stubs cleanly into Home and ``About``.

0.1.2 (2026-11-14)
------------------

* Standardized Book Title Page with publication metadata, reading instructions, and structured navigation.
* Added top-level Header Navigation (``Book``, ``People``, ``Bibliography``, ``Usage``) and dedicated Reader's Guide (``docsrc/usage/``).
* Enhanced ``People`` directory with featured Author and Translator biographical profiles.
* Standardized structural section headings and terminology in English across codex indices.

0.1.1 (2026-11-13)
------------------

* Resolve 100% of marginal ``.. folio::`` source links (264 directives + 24 badges) to Burnet OCT Greek TEI-XML line anchors via ``publish folio-links``.

0.1.0 (2026-11-12)
------------------

Initial scholarly edition and exact symbolic modeling release of ``geometor-plato`` (*Loci Mathematici et Geometrici*):

* **4-Track Synchronized Book Codex** (``docsrc/loci_mathematici/``, ``:layout: book``):

  - **Unit I — Meno** (``75d–76a``, ``81e–85d``, ``86e–87b``): Figure as limit of solid, *anamnesis* & doubling the square by the diagonal (:math:`Q = 4 + 4 = 8`), and inquiry from hypothesis (elliptic application of areas).
  - **Unit II — Theaetetus** (``147c–148b``): Theodorus's square-root diagrams (:math:`\sqrt{3}\dots\sqrt{17}`) and Theaetetus's classification of commensurable lengths (*mēkē*) and quadratic powers (*dynameis*).
  - **Unit III — Republic VI–VII** (``509d–511e``, ``525a–534e``): The Divided Line, *dianoia* vs. *noēsis*, mathematical hypotheses, and the five sciences of the Quadrivium (arithmetic, plane geometry, stereometry, astronomy, harmonics).
  - **Unit IV — Timaeus: Cosmic Proportion & World-Soul** (``31b–36d``): Continuous geometric proportion (:math:`a:b=b:c`), arithmetic & harmonic means, and the 34-pitch diatonic scale (``1..27``, 24 tones of ``9:8``, 9 *leimmata* of ``256:243``, Crantor integer base ``384``).
  - **Unit V — Timaeus: Elementary Triangles & Polyhedra** (``53c–56c``): Isosceles (:math:`1:1:\sqrt{2}`) and scalene (:math:`1:\sqrt{3}:2`, spreads :math:`1/4, 3/4, 1`) right triangles and assembly of the five cosmic solids.
  - **Unit VI — Parmenides, Philebus & Laws VII** (``137d–138a``, ``145a–b``; ``16c–26d``, ``51b–52c``; ``817e–820d``): Optical straightness, Limit (*peras*) & Unlimited (*apeiron*), pure compass-and-straightedge beauty, and three-dimensional incommensurability.

* **Exact Symbolic Engine & Interactive ``.euclid-graphic`` SVGs** (``src/geometor/plato/``):

  - Exact SymPy ``geometor.model`` constructions (``auto_intersect=False``, zero ``sp.Float``) in ``constructions.py``, rational World-Soul harmonics in ``harmonics.py``, theme-adaptive ``.euclid-graphic`` SVG exporter in ``render.py``, and Rich CLI ``geometor-plato`` in ``cli.py``.
  - Runnable exact demonstrations in ``demos/`` and Sphinx walkthroughs in ``docsrc/demos/index.rst`` (strictly separated from the historical Codex).

* **Cross-Corpus Stephanus Concordance & Apparatus**:

  - Reconciled all 58 ``plato:*`` citations across ``euclid``, ``elements``, ``proclus``, ``aristotle``, ``pacioli``, and ``hoenen`` into 36 canonical Stephanus entries in ``resources/concordance.json``, paired with SHA-256 ``sources_manifest.json``, ``glossary.json``, ``persons.json``, and ``citations.json``.
