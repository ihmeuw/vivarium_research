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

.. _2024_vivarium_mncnh_portfolio_maternal_disorders_module:

======================================
Maternal disorders module
======================================

.. contents::
  :local:
  :depth: 2

1.0 Overview
++++++++++++

This module is part of the intrapartum component and reads inputs that affect maternal disorders incidence/mortality (such as azithromycin coverage, hemoglobin exposure for wave II) and outputs incident and fatal cases of maternal disorders.

2.0 Module Diagram and Data
+++++++++++++++++++++++++++++++

There is no specific decision tree diagram for this module. Rather, the overall maternal disorders and subcause cause model documents are linked below:

* :ref:`Overall maternal disorders <2021_cause_maternal_disorders_mncnh>` and the following subcauses:

  * :ref:`Hypertensive disorders of pregnancy <2023_cause_hypertensive_disorders_of_pregnancy_mncnh>`
  * :ref:`Obstructed Labor <2021_cause_obstructed_labor_mncnh>`
  * :ref:`Postpartum Hemorrhage <2023_cause_postpartum_hemorrhage_mncnh>`
  * :ref:`Maternal Sepsis <2021_cause_maternal_sepsis_mncnh>`
  * :ref:`Residual maternal disorders <2021_cause_residual_maternal_disorders_mncnh>`

.. note::

  **Only** the mortality part of the hypertensive disorders of pregnancy model should be applied in this module.
  The incidence part was previously applied in the :ref:`pregnancy-component maternal disorders module <2024_vivarium_mncnh_portfolio_pregnancy_component_maternal_disorders_module>`.

.. note::

  There is a specific ordering that the maternal disorders subcauses should follow, specified in the "Subcause ordering" section on the :ref:`overall maternal disorders document <2021_cause_maternal_disorders_mncnh>`.

There are specific variables that will affect these cause models, summarized in the table below. Note that the factors included in this table are required inputs to the maternal disorders module.

.. list-table:: Factors that affect maternal disorders models
  :header-rows: 1

  * - Variable
    - Source module
    - Affected outcome
    - Instructions
    - Note
  * - Azithromycin coverage
    - :ref:`Intrapartum interventions <2024_vivarium_mncnh_portfolio_intrapartum_interventions_module>`
    - Maternal sepsis incidence risk
    - See the :ref:`Azithromycin intervention page <azithromycin_intervention>`
    - 
  * - Misoprostol coverage
    - :ref:`Intrapartum interventions <2024_vivarium_mncnh_portfolio_intrapartum_interventions_module>`
    - Postpartum hemorrhage incidence risk (of 300mL severity level)
    - See the :ref:`Misoprostol intervention page <misoprostol_intervention>`
    - 
  * - E-MOTIVE coverage
    - :ref:`Intrapartum interventions <2024_vivarium_mncnh_portfolio_intrapartum_interventions_module>`
    - Postpartum hemorrhage incidence risks (of 500mL and 1000mL severity levels)
    - See the :ref:`E-MOTIVE intervention page <emotive_intervention>`
    -
  * - Hemoglobin at end of pregnancy
    - :ref:`Hemoglobin component <2024_vivarium_mncnh_portfolio_hemoglobin_module>`
    - Maternal sepsis, postpartum hemorrhage, maternal depressive disorders, maternal hypertensive disorders
    - See :ref:`hemoglobin risk effects document <2023_hemoglobin_effects>`
    -

.. note::

  Future factors that will affect maternal disorders in wave II of the simulation will include cesarean sections

2.4: Module Outputs
-----------------------

Incidence (for causes other than hypertensive disorders of pregnancy), mortality, YLDs, and YLLs due to cause-specific maternal disorders.

3.0 Assumptions and limitations
++++++++++++++++++++++++++++++++

* We assume that all deaths due to maternal disorders occur during the intrapartum period prior to the postpartum period although especially for causes of deaths such as "late maternal deaths," this may not be the case.
* We assume that YLDs due to subcauses in the :ref:`Residual maternal disorders <2021_cause_residual_maternal_disorders_mncnh>` cause is spread evenly across all live/stillbirth pregnanices rather than modeling YLDs-per-case among incident cases specifically.
* We assume that abortion/miscarriage/ectopic pregnancies may not experience any maternal disorders subcauses except for those included in the :ref:`Abortion/miscarriage/ectopic pregnancy maternal disorders <2021_cause_abortion_miscarriage_ectopic_pregnancy_causes_mncnh>` cause model
* We assume there is no direct correlation between maternal disorders and LBWSG exposure apart from that induced through the iron interventions that affect maternal disorders via hemoglobin and also act on LBWSG exposure. However, maternal complications are likely to vary in frequency with gestational age. Obstructed labor incidence is more common among term than preterm births, while hemorrhage is more common among preterm and post-term than term births, for instance.

4.0 Verification and Validation Criteria
+++++++++++++++++++++++++++++++++++++++++

* Confirm outcomes for each maternal disorder (OL, sepsis, and hemorrhage) matches GBD data 
* See :ref:`the azithromycin intervention documentation page <azithromycin_intervention>`, :ref:`misoprostol intervention documentation page <misoprostol_intervention>`, and :ref:`E-MOTIVE intervention documentation page <emotive_intervention>` for V&V criteria specific to those intervention models

5.0 References
+++++++++++++++

