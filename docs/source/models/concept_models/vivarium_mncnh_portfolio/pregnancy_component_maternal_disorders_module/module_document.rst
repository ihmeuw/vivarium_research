.. role:: underline
    :class: underline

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

  Section Level 4
  ^^^^^^^^^^^^^^^

  Section Level 5
  '''''''''''''''

  The depth of each section level is determined by the order in which each
  decorator is encountered below. If you need an even deeper section level, just
  choose a new decorator symbol from the list here:
  https://docutils.sourceforge.io/docs/ref/rst/restructuredtext.html#sections
  And then add it to the list of decorators above.

.. _2024_vivarium_mncnh_portfolio_pregnancy_component_maternal_disorders_module:

=============================================
Pregnancy-component maternal disorders module
=============================================

.. contents::
  :local:
  :depth: 2

1.0 Overview
++++++++++++

This module represents
the :ref:`abortion/miscarriage/ectopic pregnancy maternal disorders model <2021_cause_abortion_miscarriage_ectopic_pregnancy_causes_mncnh>`
and the **incidence part** of the :ref:`hypertensive disorders of pregnancy model <2023_cause_hypertensive_disorders_of_pregnancy_mncnh>`,
which are applied during the pregnancy component,
unlike the rest of the maternal disorders which are applied in the intrapartum component.

2.0 Module Diagram and Data
+++++++++++++++++++++++++++++++

All instructions are detailed on
the :ref:`Abortion/miscarriage/ectopic pregnancy maternal disorders model document <2021_cause_abortion_miscarriage_ectopic_pregnancy_causes_mncnh>`
and the :ref:`Hypertensive disorders of pregnancy model document <2023_cause_hypertensive_disorders_of_pregnancy_mncnh>`.
This document also contains a list of model assumptions and limitations as well as verification and validation criteria.

**Abortion/miscarriage/ectopic pregnancy maternal disorders should only be applied to pregnancies that end in abortion/miscarriage/ectopic pregnancy.**

**Hypertensive disorders of pregnancy should only be applied to pregnancies that end in live birth or stillbirth,
and only the incidence part of the model should be applied.**

The inputs and outputs for this module are summarized in the tables below.

.. list-table:: Module required inputs
  :header-rows: 1

  * - Input
    - Source module
    - Application
    - Note
  * - Broad pregnancy outcome
    - :ref:`Initial attributes module <2024_vivarium_mncnh_portfolio_initial_attributes_module>`
    - Used to apply abortion/miscarriage/ectopic pregnancy maternal disorders only to pregnancies that end in abortion/miscarriage/ectopic pregnancy
    -
  * - Maternal age at end of pregnancy
    - :ref:`Initial attributes module <2024_vivarium_mncnh_portfolio_initial_attributes_module>`
    - Used for age-specific risk of both included kinds of maternal disorders
    - 

.. list-table:: Module outputs
  :header-rows: 1

  * - Output
    - Value
    - Note
  * - Abortion/miscarriage/ectopic pregnancy maternal disorders YLDs
    - Non-negative real number
    - 
  * - Abortion/miscarriage/ectopic pregnancy maternal disorders death
    - Binary (yes/no)
    -
  * - Abortion/miscarriage/ectopic pregnancy maternal disorders YLLs
    - Non-negative real number
    -
  * - Hypertensive disorders of pregnancy most severe category
    - Categorical (gestational hypertension/non-severe pre-eclampsia/severe pre-eclampsia/eclampsia)
    -

