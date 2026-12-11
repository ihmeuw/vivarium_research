.. _iron_fortification:

==================
Iron fortification
==================

.. contents::
    :local:

.. list-table:: Abbreviations
    :widths: 5 15
    :header-rows: 1

    * - Abbreviation
      - Definition
    * - DALY
      - Disability-adjusted life year
    * - DHS
      - Demographic and Health Surveys
    * - GBD
      - Global Burden of Disease
    * - LBWSG
      - Low birth weight and short gestation
    * - WBPRA
      - Women and birthing people of reproductive age
    * - YLDs
      - Years lived with disability
    * - YLLs
      - Years of life lost

Overview
++++++++

The following table summarizes the outcomes affected by iron
fortification in our model.

.. list-table:: Affected Outcomes
  :widths: 10 15 10 30
  :header-rows: 1

  * - Outcome
    - Effect
    - Modeled?
    - Note
  * - Anemia
    - Increases hemoglobin concentration
    - Yes
    -
  * - Maternal disorders
    - Reduces incidence
    - Yes
    - Mediated through hemoglobin
  * - Neonatal mortality
    - Increases infant birth weight
    - Yes
    - Mediated through hemoglobin of birthing parent, but modeled as a
      direct effect of iron consumption during pregnancy

Modeling strategy
+++++++++++++++++

Our model of iron fortification is split into two separate pieces with
different modeling strategies for different subsets of the population:

.. 1. We use a Vivarium microsimulation to model iron fortification among
..    pregnant people because, due to the complexity of the low birth
..    weight and short gestation (LBWSG) risk factor, microsimulation is
..    the most straightforward way to capture the effect of iron on birth
..    weight. Using Vivarium for the pregnant population also allows us to
..    capture the effect of iron on maternal disorders relatively easily.

1. For the non-pregnant population, we use a relatively simple and fast
   "multiplication model" approach to capture the effect of iron
   fortification on iron-responsive anemia.
2. For the pregnant population, we use a (more complicated and slower)
   Vivarium microsimulation, which can more easily handle the complexity
   of the low birth weight and short gestation (LBWSG) risk factor.
   Using Vivarium for the pregnant population also allows us to capture
   the effect of iron on maternal disorders relatively easily.

The following sections describe each model in more detail.

Non-pregnant anemia (multiplication model)
------------------------------------------

This model estimates the impact of iron fortification on anemia
prevalence and YLDs in the entire non-pregnant population.

.. list-table:: Population restrictions for non-pregnant anemia model
  :widths: 15 15 15
  :header-rows: 1

  * - Restriction
    - Value
    - Note
  * - Male only
    - False
    -
  * - Female only
    - False
    -
  * - Age group start
    - 0
    -
  * - Age group end
    - 125
    -
  * - Pregnant
    - False
    -

Pregnancy model (Vivarium microsimulation)
------------------------------------------

This model estimates the impact of iron fortification on anemia YLDs and
maternal disorders DALYs among pregnant people, and the impact on
neonatal mortality through increased birth weight among their newborns.

.. list-table:: Population restrictions for pregnancy model
  :widths: 15 15 15
  :header-rows: 1

  * - Restriction
    - Value
    - Note
  * - Male only
    - False
    -
  * - Female only
    - True
    -
  * - Age group start
    - 10_to_15
    -
  * - Age group end
    - 50_to_54
    -
  * - Pregnant
    - True
    -
