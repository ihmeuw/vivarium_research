.. _iron_fortification:

==================
Iron fortification
==================

.. attention::

  This intervention model was developed for the :ref:`2026 Large-Scale
  Food Fortification (LSFF) <2026_concept_model_vivarium_gates_lsff>`
  project.

.. contents::
    :local:

.. list-table:: Abbreviations
    :widths: 5 15
    :header-rows: 1

    * - Abbreviation
      - Definition
    * - GBD
      - Global Burden of Disease
    * - LBWSG
      - Low birth weight and short gestation
    * - LSFF
      - Large-scale food fortification
    * - MNCNH
      - Maternal, newborn, and child nutrition and health
    * - RR
      - Risk ratio
    * - UI
      - Uncertainty interval
    * - WBPRA
      - Women and birthing people of reproductive age
    * - WRA
      - Women of reproductive age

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
    - Mediated through hemoglobin during and after pregnancy
  * - Infant birth weight
    - Increases birth weight
    - Yes
    - Mediated through hemoglobin of birthing parent, but modeled as a
      direct effect of iron consumption during pregnancy

Modeling strategy
+++++++++++++++++

Hemoglobin and anemia
---------------------

We model the effect of iron fortification on hemoglobin in both the
pregnancy microsimulation and in the non-pregnant anemia population
model notebook.

Population for hemoglobin effects
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

We model the effect of iron fortification on hemoglobin (hence on anemia
status, which is a deterministic function of hemoglobin level) among the
entire population.

.. list-table:: Population restrictions for iron effect on hemoglobin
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

However, we will use different simulation models for the pregnant and
non-pregnant populations, as described on the concept model page.

.. todo::

    Add link to appropriate section of concept model page once
    documentation exists for the different simulation models (pregnancy
    microsimulation and non-pregnant anemia notebook).

Effect size for hemoglobin
~~~~~~~~~~~~~~~~~~~~~~~~~~

Our effect sizes for iron fortification on hemoglobin are measured as
mean differences in population hemoglobin concentration between
fortified and unfortified groups. Note that this inherently treats iron
fortification as a binary variable, "fortified" vs "not fortified,"
rather quantifying a continuous dose-response effect. Thus we are unable
to quantify differences in effects due to different concentrations of
iron or different intake levels in the population.

.. _iron_fortification_hemoglobin_effect_size_table:

.. list-table:: Effect size on hemoglobin concentration
  :header-rows: 1

  * - Population
    - Vehicle
    - Effect size (95% UI)
    - Source
    - Note
  * - All
    - Wheat
    - +2.08 g/L (-0.76--4.4)
    - [Dorbu-2026]_
    - Study population is WRA, but we apply the effect to everyone
  * - All
    - Rice
    - +3.24 g/L (0.9--5.68)
    - [Dorbu-2026]_
    - Study population is WRA, but we apply the effect to everyone
  * - All
    - Salt
    - +4.8 g/L (2.9--6.6)
    - [Lall-2026]_
    -
  * - All
    - Bouillon
    - +4.2 g/L (2.8--5.6)
    - [Gera-2012]_
    - Effect is measured across multiple vehicles, as we could not find
      an effect size specific to bouillon. [#]_ [Jalal-2023]_ reports an
      effect size of +6.22 (1.60--10.83) for condiments in general, but
      we went with the more conservative effect from [Gera-2012]_.

.. [#]

    There is a study that should soon publish a bouillon-specific effect
    size and we can use it as an external validation when it comes out,
    or update this effect size if the timing is right: the Condiment
    Micronutrient Innovation Trial (CoMIT) in northern Ghana
    [Engle-Stone-2024]_, run by UC Davis and the University of Ghana
    (PIs Reina Engle-Stone and Seth Adu-Afarwuah). The trial's homepage
    is https://bouillon.ucdavis.edu/

In addition to the effect sizes above, [Athe-2020]_ reports an effect
size of +4.45 g/L (95% UI: 2.73--6.17) among pregnant women
specifically, irrespective of vehicle, but we are not currently using
this effect size in our model.

Also, [Luo-2026]_ simulates the impact of iron fortification on
hemoglobin and anemia among WRA in India, which could provide an
interesting comparison for our results.

.. note::

    We are currently not modeling uncertainty in the :ref:`LSFF project
    <2026_concept_model_vivarium_gates_lsff>`, but if we add uncertainty
    later, a normal distribution could be appropriate for all of the
    above effect sizes (although some have slightly asymmetric
    uncertainty intervals).

.. note::

    [Dorbu-2026]_ also reports a dose-response effect size of iron
    fortification on hemoglobin (in section 3.12): "For each 1 mg/day
    increase in fortification iron consumed, the mean change in
    hemoglobin increased by 0.194 g/L on average (95% CrI 0.009,
    0.446)." It may be desirable to replace the binary effect sizes
    above with this dose-response relationship, which is used in
    [Luo-2026]_. However, this is a significant change in modeling
    strategy that will require substantial model updates, so we have not
    yet prioritized it. It may be worth doing a back-of-the-envelope
    calculation to estimate how this alternative strategy would compare
    to our current results.

Maternal disorders
------------------

We model the effect of iron fortification on maternal disorders in the
pregnancy microsimulation. The effect on maternal disorders is
**entirely mediated through the effect on hemoglobin during pregnancy**,
so the effect is the composition of the :ref:`hemoglobin effect sizes
above <iron_fortification_hemoglobin_effect_size_table>` and GBD's
:ref:`hemoglobin risk effects <2019_risk_effect_iron_deficiency>` on
maternal disorders.

.. note::

    The above :ref:`hemoglobin risk effects
    <2019_risk_effect_iron_deficiency>` document was written for GBD
    2019, but the same modeling strategy applies to GBD 2021. We are
    still using the GBD 2021 hemoglobin risk effects on maternal
    disorders in the :ref:`LSFF project
    <2026_concept_model_vivarium_gates_lsff>` because, due to
    substantial changes in GBD methodology that would necessitate
    breaking the maternal disorders cause model apart and updating to
    non-log-linear risk effects, we did NOT update this model to GBD
    2023.

    On the other hand, the :ref:`maternal disorders model
    <2021_cause_maternal_disorders>` itself *is* updated to GBD 2023,
    but it uses the same modeling strategy as for GBD 2021 and NOT the
    new modeling strategy described in the :ref:`GBD 2023 maternal
    disorders document for the MNCNH Portfolio project
    <2021_cause_maternal_disorders_mncnh>`.

    The versions of both the hemoglobin risk effects model and the
    maternal disorders model used in the LSFF project match what was
    done in the :ref:`Nutrition Optimization project
    <2021_concept_model_vivarium_nutrition_optimization_pregnancies>`.

    .. todo::

        Move the contents of this note to the LSFF concept model page
        when we document the simulation components.

Population for maternal disorders effects
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Maternal disorders are health complications that arise during pregnancy,
childbirth or the postpartum period, so we model the effect of iron
fortification on maternal disorders among women and birthing people (WBPRA) who are pregnant or postpartum.

.. list-table:: Population restrictions for iron effect on maternal disorders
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
    - This is the oldest age group for the *initial* population in the
      pregnancy microsimulation, but simulants may enter the next age
      group during pregnancy or the postpartum period, and the effects
      of iron fortification still apply for these older simulants.
  * - Other
    - Pregnant or postpartum
    -

Birth weight
------------

It is well established that iron intake during pregnancy affects birth
weight. We model iron fortification among pregnant people in the
pregnancy microsimulation, and then the child microsimulation estimates
the effect of birth weight on neonatal mortality via the :ref:`low birth
weight and short gestation (LBWSG) risk effects model
<2021_risk_effect_lbwsg>`.

Population for birth weight effects
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

We capture the effect of iron fortification on birth weight by modeling
iron fortification among the pregnant population, which is a subset of
WBPRA.

.. list-table:: Population restrictions for iron effect on birth weight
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
    - This is the oldest age group for the *initial* population in the
      pregnancy microsimulation, but simulants may enter the next age
      group during pregnancy, and the effects of iron fortification
      still apply for these older simulants.
  * - Pregnant
    - True
    -

Effect size for birth weight
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

[Athe-2020]_ reports risk ratios for iron fortification on the binary
outcomes of low birth weight and preterm birth (see :ref:`below
<iron_fortification_low_birth_weight>`), but we found no studies
directly measuring the effect of iron fortification on birth weight as a
continuous variable. However, [Haider-2013]_ reports a dose-response
relationship for iron supplementation on birth weight. We assume that
this effect will also apply at the lower iron levels found in fortified
foods.

.. list-table:: Effect size on birth weight
  :header-rows: 1

  * - Population
    - Vehicle
    - Effect size (95% UI)
    - Source
    - Note
  * - Pregnant people
    - All
    - +1.670 (0.729--2.611) g birth weight per 1 mg/day additional iron
      intake
    - [Haider-2013]_
    - This is a meta-analysis of iron supplementation in pregnancy, but
      we assume that the dose-response relationship will remain valid at
      the lower iron doses from fortification. We use the reported
      effect from trials with iron dose up to 66 mg/day; the reported
      effect from all trials including larger doses was +1.510
      (0.600--2.420) g birth weight per mg/day iron.

Note that [Haider-2013]_ found evidence of non-linearity among trials
with doses up to 66 mg/day (P<0.001), and their spline fit suggests a
steeper effect at low doses (roughly 13 g per mg/day below 40 mg/day, by
visual inspection). We use the reported linear estimate because the
spline is fit to sparse data and implies an implausible decline at
higher doses (see figure below); the linear estimate is likely
conservative for fortification-level doses.

.. figure:: haider_2013_supp_fig_15.png
  :width: 600px
  :align: center

  Supplementary fig 15 from [Haider-2013]_: Exposure-response
  relationship between iron dose up to 66 mg/day and birth weight.

.. note::

  The :ref:`GBD 2023 hemoglobin risk effects <2023_hemoglobin_effects>`
  include risk curves for the effect of hemoglobin on low birth weight
  and on preterm birth. In the :ref:`MNCNH Portfolio project
  <2024_concept_model_vivarium_mncnh_portfolio>`, we have used these
  risk curves to derive continuous shifts in birth weight and
  gestational age. If we update our hemoglobin risk effects model for
  the :ref:`LSFF project <2026_concept_model_vivarium_gates_lsff>`, we
  could use the same approach here, modeling the mediation of the effect
  of iron on birth weight (and gestational age) through hemoglobin,
  instead of using the direct effect from [Haider-2013]_ above. However,
  this would require substantial model updates, and we have not yet
  prioritized it.

.. _iron_fortification_low_birth_weight:

Risk ratio for low birth weight
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For reference, we record the risk ratio (RR) from [Athe-2020]_ for the
effect of iron fortification on low birth weight. This RR is not used as
input in the model, but it can be use for external validation of the
effect from [Haider-2013]_ captured in our results.

.. list-table:: Risk ratio for iron fortification effect on low birth weight
  :header-rows: 1

  * - Population
    - Vehicle
    - Effect size (95% UI)
    - Source
    - Note
  * - Pregnant people
    - All
    - RR = 0.82 (0.65--1.05)
    - [Athe-2020]_
    - Not used directly in model, but can be used for validation. Note
      that the 95% interval crosses the null.

Assumptions and limitations
+++++++++++++++++++++++++++

* Our effect size on hemoglobin treats fortification as a binary
  variable rather than using a continuous measure of iron intake from
  fortification, so we are unable to quantify differences in effects due
  to different concentrations of iron or different intake levels in the
  population.
* The effect size on hemoglobin in [Dorbu-2026]_ was measured among WRA,
  but we are applying it to the entire population.
* Our effect size on birthweight from [Haider-2013]_ comes from studies
  about iron supplementation rather than iron fortification, and we are
  assuming that the estimated dose-response relationship remains valid
  at the lower iron doses used in fortification.

References
++++++++++

.. [Athe-2020]
    Athe R, Dwivedi R, Pati S, Mazumder A, Banset U. Meta-analysis
    approach on iron fortification and its effect on pregnancy and its
    outcome through randomized, controlled trials. J Family Med Prim
    Care. 2020 Feb 28;9(2):513-519.
    https://doi.org//10.4103/jfmpc.jfmpc_817_19. PMID: 32318374; PMCID:
    `PMC7114015 <https://pmc.ncbi.nlm.nih.gov/articles/PMC7114015/>`_.

.. [Dorbu-2026]
    Dorbu AD, Waddel HB, Chadha MK, de Romaña DL, Arabi M, Moore RH,
    Mehta C, Pachón H. Nutritional Anemia Reductions Due to Food
    Fortification Among Women of Childbearing Age: A Literature Review
    and Bayesian Meta-Analysis. Matern Child Nutr. 2026
    Mar;22(1):e13801. https://doi.org/10.1111/mcn.13801. Epub 2025 Feb
    1. PMID: `39899434 <https://pubmed.ncbi.nlm.nih.gov/39899434/>`_;
    PMCID: PMC12647971.

.. [Engle-Stone-2024]
    Engle-Stone R, Wessells KR, Haskell MJ, Kumordzie SM, Arnold CD,
    Davis JN, Becher ER, Fuseini AD, Nyaaba KW, Tan X, Adams KP, Lietz
    G, Vosti SA, Adu-Afarwuah S. Effect of multiple
    micronutrient-fortified bouillon on micronutrient status among women
    and children in the Northern Region of Ghana: Protocol for the
    Condiment Micronutrient Innovation Trial (CoMIT), a community-based
    randomized controlled trial. PLoS One. 2024 May 6;19(5):e0302968.
    https://doi.org//10.1371/journal.pone.0302968. PMID: `38709803
    <https://pubmed.ncbi.nlm.nih.gov/38709803/>`_; PMCID: PMC11073681.

.. [Gera-2012]
    Gera T, Sachdev HS, Boy E. Effect of iron-fortified foods on
    hematologic and biological outcomes: systematic review of randomized
    controlled trials. Am J Clin Nutr. 2012 Aug;96(2):309-24.
    https://doi.org//10.3945/ajcn.111.031500. Epub 2012 Jul 3. PMID:
    `22760566 <https://pubmed.ncbi.nlm.nih.gov/22760566/>`_.

.. [Haider-2013]
    Haider BA, Olofin I, Wang M, Spiegelman D, Ezzati M, Fawzi WW;
    Nutrition Impact Model Study Group (anaemia). Anaemia, prenatal iron
    use, and risk of adverse pregnancy outcomes: systematic review and
    meta-analysis. BMJ. 2013 Jun 21;346:f3443.
    https://doi.org//10.1136/bmj.f3443. PMID: 23794316; PMCID:
    `PMC3689887
    <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3689887/>`_.

.. [Jalal-2023]
    Jalal CS, De-Regil LM, Pike V, Mithra P. Fortification of condiments
    and seasonings with iron for preventing anaemia and improving
    health. Cochrane Database Syst Rev. 2023 Sep 1;9(9):CD009604.
    https://doi.org/10.1002/14651858.CD009604.pub2. PMID: `37665781
    <https://pubmed.ncbi.nlm.nih.gov/37665781/>`_; PMCID: PMC10472972.

.. [Lall-2026]
    Lall G, Zimmermann MB, Schultink W, Larson LM. The Effects of Salt
    Fortified with Multiple Nutrients on Health Outcomes in Children,
    Adolescents, and Adults: A Systematic Review and Meta-Analysis. Adv
    Nutr. 2026 Jan;17(1):100567.
    https://doi.org/10.1016/j.advnut.2025.100567. Epub 2025 Dec 4. PMID:
    `41352484 <https://pubmed.ncbi.nlm.nih.gov/41352484/>`_; PMCID:
    PMC12796936.

.. [Luo-2026]
    Luo H, Lambert E, Hu X, Chadha M, Romaña DL, Arabi M, Pachón H.
    Quantifying the Potential Impact of Food Fortification on Iron
    Intake, Hemoglobin Concentration and Anemia Prevalence Among Women
    of Reproductive Age in India. Matern Child Nutr. 2026
    Jul;22(3):e70181. https://doi.org/10.1111/mcn.70181. PMID: 42634923;
    PMCID: `PMC13501248
    <https://pmc.ncbi.nlm.nih.gov/articles/PMC13501248/>`_.
