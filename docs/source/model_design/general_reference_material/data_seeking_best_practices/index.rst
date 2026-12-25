..
  Section title decorators for this document:

  ==============
  Document Title
  ==============
  Section Level 1
  ---------------
  Section Level 2
  +++++++++++++++
  Section Level 3
  ~~~~~~~~~~~~~~~
  Section Level 4
  ^^^^^^^^^^^^^^^
  Section Level 5
  '''''''''''''''

  The depth of each section level is determined by the order in which each
  decorator is encountered below. If you need an even deeper section level, just
  choose a new decorator symbol from the list here:
  https://docutils.sourceforge.io/docs/ref/rst/restructuredtext.html#sections
  And then add it to the list of decorators above.

.. _data_seeking_best_practices:

==============================
Data seeking best practices
==============================

.. contents::
   :local:

Purpose and scope
-----------------

This page describes how to find, record, and document literature for Vivarium
model design so that the work can be reproduced and reused. It covers two kinds
of literature work:

- **Concept model review:** learning a topic well enough to decide what belongs
  in the model and how the pieces connect, such as causes, risk factors,
  interventions, causal pathways, and population scope. This work is more
  exploratory.
- **Model input searches and extraction:** finding and recording specific
  numbers for model use, such as effect sizes and intervention coverage.

The goal is reproducibility: anyone can see what was reviewed, when, what was
found, and why choices were made, without duplicating the work.

This page does not cover study designs and bias (see :ref:`Finding and
Evaluating Studies in Literature <general_literature>`) or the criteria for
formal systematic reviews (see the library guide in the next section).

Guides and resources
--------------------

- Systematic Reviews: A Library Guide (IHME intranet): the reference for formal
  systematic and scoping reviews, and the place to find librarian support
  [IHME_library_guide]_.
- Back to the basics: Guidance for designing good literature searches
  [Gionfriddo_2024]_.
- Guide to evidence sources for model elements: the source of the evidence table
  in the next section [Zechmeister-Koss_2014]_.
- Building concept tables (Yale): a tutorial for turning a question into search
  concepts [Yale_concept_tables]_.
- Citation analysis tools: a list of tools for citation searching
  [Citation_analysis_tools]_.

Types of reviews
----------------

- **Literature review:** a flexible summary of existing work on a topic, with
  sources chosen by the reviewer and no formal protocol. It is the main use of
  this page: a documented, reproducible search and summary scoped to a concept
  model or a set of model inputs.
- **Scoping review:** a structured, protocol-driven search that maps what
  evidence exists on a broad topic (study types, concepts, gaps) without
  appraising study quality or pooling results.
- **Systematic review:** answers a focused question using a pre-set protocol, a
  comprehensive search, explicit criteria, and appraisal of the included
  studies.
- **Umbrella review:** a review of existing systematic reviews.
- **Meta-analysis:** statistical pooling of results from several studies, often
  part of a systematic review.

Systematic and scoping reviews follow formal protocols and reporting standards.
This page is not a guide to those criteria; use the library guide above.

Source types for model inputs
-----------------------------

Where to look depends on the kind of model element you need. The table condenses
the guide to evidence sources for model elements [Zechmeister-Koss_2014]_ (its
Table 3) into a short list for the elements used in Vivarium models; see the
guide for the full table and its citations.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Model element
     - Typical sources
   * - Effect sizes
     - Meta-analyses and systematic reviews of RCTs, individual RCTs,
       observational studies
   * - Baseline and natural history of disease
     - Cohort and registry studies and trial control arms; national statistics,
       population surveys, and surveillance data
   * - Resource use
     - Country routine survey data; systematic reviews of resource use studies;
       cross-sectional studies and clinical practice guidelines; subnational
       surveys or expert opinion
   * - Unit costs
     - Cost-effectiveness studies and micro-costing studies; systematic reviews
       of costing studies; national price lists and accounting data; WHO price
       database for traded goods

For more information about study designs, see :ref:`Finding and Evaluating
Studies in Literature <general_literature>`.

Before searching
----------------

Think through the following before conducting your search:

#. **Purpose.** State the question and which concept model component or model
   input it informs.
#. **Inclusion criteria.** Define the population, the measure and its
   definition, the exposure or intervention and comparator (for effect sizes),
   and the acceptable study designs.
#. **Exclusion criteria.** List what you will leave out and why.
#. **Databases.** Choose databases that fit the model element or input type (see
   below).
#. **Date range.** Set the earliest and latest publication dates to search.
#. **Search concepts.** Draft the concepts and synonyms that will become the
   search string.

Choosing databases
++++++++++++++++++

Different databases suit different questions. The library guide
[IHME_library_guide]_ has a table with coverage, indexing, and details for each
one.

- **PubMed:** biomedical literature (MEDLINE), with automatic mapping to MeSH
  terms.
- **Embase:** biomedical journals and conferences, with strong international and
  drug coverage.
- **Scopus** and **Web of Science:** multidisciplinary, with extensive citation
  searching.
- **APA PsycInfo:** psychology and related fields.
- **CINAHL:** nursing and allied health.
- **SciFinder-n:** chemistry, substances, and patents.
- **IPA:** pharmaceuticals and the pharmaceutical industry.

Grey literature
+++++++++++++++

Google and other web searches are useful for grey literature, such as government
documents and reports from non-governmental organizations. They are especially
useful for national guidelines and WHO recommendations.

Searching
---------

Build the search string
+++++++++++++++++++++++

#. **Get oriented.** Run a broad search (Google, Claude, etc.) to learn the
   jargon and shape a search strategy. Use this only to plan the search, not as
   a source to cite.
#. **Look for existing syntheses first.** Check for meta-analyses, Cochrane
   Reviews, and WHO guidelines before searching for primary studies.
#. **Build a concept table.** List each concept with its synonyms and controlled
   vocabulary terms [Yale_concept_tables]_. Librarians are a good resource for
   this; see the library guide [IHME_library_guide]_.
#. **Combine with Boolean operators,** wildcards, and MeSH terms. Prefer one
   Boolean string over many separate searches.
#. **Tune the size.** Make the search broader or narrower depending on how many
   results come back.

Citation pearl growing
++++++++++++++++++++++

Pearl growing [Schlosser_2006]_ starts from one or more relevant articles and
uses the terms they are indexed under in a database to find more. It can be
repeated as new articles refine the search, and it can be used to build the
search string or as a supplementary search.

Supplementary search methods
++++++++++++++++++++++++++++

Supplementary methods find studies the main search string may miss. Citation
searching is recommended for topics that are difficult to search for
[Hirt_2024]_.

**Citation searching terms**

- **Seed reference:** a relevant article known beforehand, used as the starting
  point.
- **Forward citation searching:** find studies that cite a seed reference.
- **Backward citation searching:** find studies cited by a seed reference.
  Checking reference lists is the same idea.
- **Iterative citation searching:** repeat the method on the new studies it
  finds.

**Tools**

- Web of Science and Scopus are the best-known citation indexes for forward and
  backward searching.
- PubMed's "Cited by other articles" section supports forward searching, but it
  may be limited to PubMed Central and so is less robust.

**Finding similar articles**

- Co-citation and bibliographic coupling find papers whose references overlap
  with the seed reference: Web of Science "Related records" and Scopus "Related
  documents."
- Text-based similarity compares words in titles, abstracts, and MeSH terms:
  PubMed "Similar articles" and SciLit "Related articles."

Logging searches
----------------

Log every search so someone else can rerun it. Save the raw export of the
results alongside the log, with the date in the filename.

.. list-table::
   :header-rows: 1

   * - Database
     - Search string
     - Filters
     - Date run
     - Hits
     - Export file
   * - [e.g., PubMed]
     - [full string as run]
     - [date range, language, etc.]
     - [YYYY-MM-DD]
     - [count]
     - [filename]

For supplementary methods, also record the seed reference, how the new studies
relate to it, and the platform used.

.. list-table::
   :header-rows: 1

   * - Seed reference
     - Method
     - Platform
     - Date run
     - Hits
   * - [citation or DOI]
     - [e.g., forward citation searching]
     - [e.g., Web of Science]
     - [YYYY-MM-DD]
     - [count]

Storing sources and screening
-----------------------------

.. list-table::
   :header-rows: 1
   :widths: 25 40 35

   * - Tool
     - Use it for
     - Limits
   * - Zotero
     - Storing citations, abstracts, and PDFs; screening; deduplication;
       tagging; exporting to Excel
     - Tag-based screening is basic: no keyword highlighting or exclusion-reason
       fields
   * - Screening tool (DistillerSR, or Rayyan)
     - Title and abstract screening of larger result sets, with a decision log
     - Needs access or setup; export decisions to keep the record; better for
       more formal systematic reviews
   * - Excel
     - Extraction sheet; screening only for small sets
     - PubMed's direct CSV export omits abstracts, and reading abstracts in
       cells is slow

Extraction
----------

Record what you take from each included source in an extraction sheet, keyed by
DOI or PMID and linked to the source in Zotero. When extracting, include:
citation, year, location, population, study design, type of measure, measure,
uncertainty, limitations. This will help decide which sources to use.

When multiple values exist
++++++++++++++++++++++++++

A model input often has several candidate values. Choose the one that best fits
the model, and record why. Compare candidates on:

- **Fit with the model:** study population, location, and exposure and outcome
  definitions.
- **Study quality and design:** see :ref:`Finding and Evaluating Studies in
  Literature <general_literature>`.
- **Recency and scope.**
- **Precision and sample size.**

If no single value is best, say so and document how you handled it. The options
are:

- Combine values with a simple average, a weighted estimate, or a pooled
  meta-analysis.
- Use several values to represent uncertainty or in a sensitivity analysis.

The right choice depends on the input, so document the choice and discuss it
with the team.

Documenting the review
----------------------

Put the write-up in the additional background of the concept model, or on the
relevant cause, risk, or intervention page. Use this template:

.. code-block:: text

   We conducted a literature review on [topics] in [Month, Year] that yielded
   the following key resources and takeaways:

   ### Overview of what is known
   Findings, key sources, and the values chosen with reasons.

   ### Considered but not used
   Here are some things we came across that look related but that we decided are
   not relevant here because of [reason].

   ### Literature review details
   The plan, databases, search strings, dates and hit counts, with links to the
   Zotero collection, screening log, and extraction sheet.

- The list of topics lets readers see what has already been considered.
- The date lets readers limit a new search to work published afterwards.
- The review details go at the end, so the overview stays readable.

Keeping the review current
--------------------------

This can be useful when rehydrating a model after a couple years, where new
information may have come out since last working on the model.

#. Rerun the saved search string in each database and log the new date and hit
   count.
#. Screen only records published since the last search date.
#. Update the extraction sheet and any model inputs that change.
#. Add a dated changelog entry to the write-up.

References
----------

.. [Citation_analysis_tools] Citation analysis tools. start.me.
   https://start.me/p/Rn5m5a/citation-analysis-tools

.. [Gionfriddo_2024] Gionfriddo MR, McClendon C, Nolfi DA, Kalarchian MA, Covvey
   JR. Back to the basics: Guidance for designing good literature searches. Res
   Social Adm Pharm. 2024;20(4):463-468.
   https://doi.org/10.1016/j.sapharm.2024.01.009

.. [Hirt_2024] Hirt J, Nordhausen T, Fuerst T, Ewald H, Appenzeller-Herzog C;
   TARCiS study group. Guidance on terminology, application, and reporting of
   citation searching: the TARCiS statement. BMJ. 2024;385:e078384.
   https://doi.org/10.1136/bmj-2023-078384

.. [IHME_library_guide] Systematic Reviews: A Library Guide. IHME intranet.
   https://hub.ihme.washington.edu/spaces/INTRANET/pages/158034336/Systematic+Reviews+A+Lib+Guide

.. [Schlosser_2006] Schlosser RW, Wendt O, Bhavnani S, Nail-Chiwetalu B. Use of
   information-seeking strategies for developing systematic reviews and engaging
   in evidence-based practice: the application of traditional and comprehensive
   Pearl Growing. A review. Int J Lang Commun Disord. 2006;41(5):567-582.
   https://doi.org/10.1080/13682820600742190

.. [Yale_concept_tables] Building concept tables. Yale University Library,
   Harvey Cushing/John Hay Whitney Medical Library.
   https://library.medicine.yale.edu/research-support/tutorials/evidence-based-practice/building-concept-tables/

.. [Zechmeister-Koss_2014] Zechmeister-Koss I, Schnell-Inderst P, Zauner G.
   Appropriate evidence sources for populating decision analytic models within
   health technology assessment (HTA): a systematic review of HTA manuals and
   health economic guidelines. Med Decis Making. 2014;34(3):288-299.
   https://doi.org/10.1177/0272989X13509406
