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

Some simulation models are organized into releases. Releases are ways of organizing
larger projects into manageable units to help
create iterative progress and allow for better communication and project tracking.
A release generally includes all items related to a certain topic, a set of results, or a
research question. The scope of the release is up to the research team members.

Releases follow a standard, structured model approach, as outlined below. 

#. The research team generates a concept model document for the release. Further information on the requirements for the concept model document are below.
#. The research team has a concept model meeting with the engineering team to discuss the plan and integrates feedback.
#. Once approved, the research team finalizes the model run tracker with scoped runs.
#. Model runs can then be iteratively formally documented on Vivarium Research, implemented, and V&V'ed.
#. The model will be implemented in a release epic, which is merged once all runs within a release are complete and the release has been V&V'ed.

Some general rules followed for releases include:

#. Releases and model runs generally follow this naming convention:

  #. Releases are named according to the topic of the release. An example of a release name is "PPH and EMOTIVE".
  #. Model runs are also named according to the topic of the run. An example of a model run name is "PPH split at <300".
  #. Bugfix runs are assigned numbers following the model run name, such as "PPH split at <300 bugfix 1".
  
#. Generally, there should not be runs outside of a current release. If new items arise, the run should either be added to the release formally in the model tracker, or a Jira ticket should be made and the run will be prioritied after the release.


.. _concept_model_documents:

2.0 Concept Model Documents
+++++++++++++++++++++++++++

Concept model documents are a midpoint between initial research and formal
documentation on Vivarium Research. They serve to help communicate existing
plans and ideas with team members without requiring the overhead of formal
documentation.

Concept model documents for a release should contain:

#. A scope of work for the release. Include relevant notes about what is included and out of scope.
#. A list of model runs planned for the release.
#. An overview of all model components.
#. An outline for model development.
#. Preliminary data seeking.
#. Planned additional analyses or data generation expected. Include any back of the envelope calculations.
#. Key assumptions for team review.

.. todo::
  Create a concept model template and/or folder where concept model documents are saved.