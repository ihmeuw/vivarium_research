.. _model_releases_and_concept_model_documents:

==========================================
Model Releases and Concept Model Documents
==========================================
..
  Section title decorators for this document:

  ==============
  Document Title
  ==============

  Section Level 1 (#.0)
  +++++++++++++++++++++
  
  Section Level 2 (#.#)
  ---------------------

  Section Level 3 (#.#.#)
  ~~~~~~~~~~~~~~~~~~~~~~~

.. contents::
  :local:
  :depth: 3

.. _model_releases:

1.0 Model Releases
++++++++++++++++++

Simulation models are organized into releases. A release generally includes all items related to a
certain topic, such as a specific disease area and treatments, a set of results, or a
research question. The scope of the release is up to the research team members.
Releases are ways of organizing larger projects into manageable units to help
create iterative progress and allow for better communication and project tracking.

Releases follow a standard, structured model approach, as outlined below. 

#. The research team generates a concept model document for the release. Further information on the requirements for the concept model document is ADD LINK.
#. The research team has a concept model meeting with the engineering team to discuss the plan and iterates as needed based on feedback.
#. Once approved, the research team finalizes the model run tracker with scoped runs.
#. Model runs can be iteratively formally documented on Vivarium Research, implemented, and V&V'ed.
#. The model will be implemented in a release epic, which is merged once all runs within a release are complete and the release has been V&V'ed.

Some general rules followed for releases include:

#. Releases and model runs generally follow this naming convention:
  #. Releases are named according to the topic of the release. An example of a release name is "PPH and EMOTIVE".
  #. Model runs are also named according to the topic of the run. An example of a model run name is "PPH split at <300".
  #. Bugfix runs are assigned numbers following the model run name, such as "PPH split at <300 bugfix 1".
#. Runs outside of the release should wait until after the release is complete and merged. If new items arise, the run should either be added to the release formally in the model tracker, or a Jira ticket should be made and the run will be prioritied after the release.


.. _concept_model_documents:

2.0 Concept Model Documents
+++++++++++++++++++++++++++

Words
