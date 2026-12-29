.. _folic_acid_fortification:

========================
Folic acid fortification
========================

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
    * - DFE
      - Dietary folate equivalent
    * - DHS
      - Demographic and Health Surveys
    * - GBD
      - Global Burden of Disease
    * - LSFF
      - Large-scale food fortification
    * - NTDs
      - Neural tube defects
    * - RBC folate
      - Red blood cell folate
    * - TFR
      - Total fertility rate
    * - WBPRA
      - Women and birthing people of reproductive age

Overview
++++++++

Folic acid fortification is the addition of synthetic vitamin B9
(folate) to staple foods—such as flour, bread, pasta, rice, and
breakfast cereals—to prevent neural tube defects (NTDs) like spina
bifida and anencephaly. Folic acid fortification may also help reduce
folate deficiency anemia, but evidence for this effect is limited. For
more information about the history of folic acid fortification, see
[Crider-2011]_.

The following table summarizes the outcomes affected by folic acid
fortification in our model.

.. list-table:: Affected Outcomes
  :widths: 15 15 15 30
  :header-rows: 1

  * - Outcome
    - Effect
    - Modeled?
    - Note
  * - Neural tube defects
    - Reduces birth prevalence
    - Yes
    - Mediated through pre-pregnancy RBC folate levels of birthing
      parent
  * - Anemia
    - Increases hemoglobin concentration
    - Yes, in Ethiopia only
    - Mediated through serum folate. Based on highly speculative
      evidence.

Modeling strategy
+++++++++++++++++

Neural tube defects via RBC folate
----------------------------------

It has been found that incidence of NTDs is associated with red blood
cell (RBC) folate levels (but is not as well predicted by serum folate).
We model the effect of folic acid fortification on NTDs as entirely
mediated through RBC folate, using the effect size measured in
[Crider-2014]_.

.. todo::
    Add risk effects and risk exposure pages for RBC folate, and link to
    them from here, similar to how the :ref:`IV iron page for MNCNH
    <intervention_iv_iron_antenatal_mncnh>` links to the
    :ref:`Hemoglobin risk effects page <2023_hemoglobin_effects>` for
    birth weight and gestational age, for example. These pages could
    just be labeled "blood folate" and include exposure and effects for
    serum folate as well, which is needed for the anemia model below.

Population for NTD model
~~~~~~~~~~~~~~~~~~~~~~~~

The neural tube develops early in pregnancy, so in order to prevent
NTDs, the birthing person must achieve adequate folate levels before
they become pregnant. Thus the target population for folic acid
fortification is non-pregnant women and birthing people of reproductive
age (WBPRA). To match our data sources, we use the Demographic and
Health Surveys (DHS) definition of WBPRA (ages 15-50) rather than GBD's
definition (ages 10-54).

.. list-table:: Population restrictions for neural tube defects model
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
    - 15
    -
  * - Age group end
    - 50
    -
  * - Pregnant
    - False
    -

Effect size for NTD model
~~~~~~~~~~~~~~~~~~~~~~~~~

Following [Marchetta-2015]_, we model the effect of folic acid
fortification on RBC folate as a power law, also called a `constant
elasticity model`_. Specifically, we assume that

.. math::
    \text{RBC}(F) = k\cdot F^\varepsilon,

where :math:`F` is *total* folate intake (including natural dietary
folate and folate from fortification, measured in dietary folate
equivalents (DFEs) [#]_), :math:`\text{RBC}(F)` is the RBC folate level
corresponding to :math:`F`, :math:`k` is a constant, and
:math:`\varepsilon` is the elasticity_ of :math:`\text{RBC}` with
respect to :math:`F`. With this model, if :math:`F` changes by a fixed
ratio, say :math:`F_1/F_0`, then :math:`\text{RBC}` also changes by a
fixed ratio, namely :math:`(F_1/F_0)^\varepsilon`. Equivalently, an
infinitesimal change of :math:`X\%` in :math:`F` leads to an
infinitesimal change of :math:`\varepsilon \cdot X\%` in
:math:`\text{RBC}` (where :math:`X = 100 \cdot dF/F`). Thus, the
elasticity :math:`\varepsilon` quantifies the dose-response
relationship of :math:`F` on :math:`\text{RBC}`, so :math:`\varepsilon`
is the effect size of the model.

However, [Marchetta-2015]_ looked specifically at natural food folate as
opposed to synthetic folic acid from fortification. Thus, rather
than using Marchetta's value of :math:`\varepsilon = 0.64` for the
elasticity, we derive a different value, :math:`\varepsilon = 0.43`,
based on [Crider-2019]_ and [Tessema-2026]_, which looked specifically
at folic acid fortification. See the comments in `PR 37 of the model
repository`_ for an explanation of how this value of :math:`\varepsilon`
was derived.

.. _constant elasticity model:
    https://en.wikipedia.org/wiki/Isoelastic_function
.. _elasticity:
    https://en.wikipedia.org/wiki/Elasticity_of_a_function
.. _PR 37 of the model repository:
    https://github.com/ihmeuw/vivarium_gates_lsff_2026/pull/37

.. list-table:: Effect size on red blood cell folate
  :header-rows: 1

  * - Population
    - Effect size
    - Uncertainty
    - Note
  * - Non-pregnant women and birthing people of reproductive age
    - :math:`\varepsilon = 0.43` (elasticity of RBC folate concentration
      with respect to total folate intake)
    - None modeled, but a plausible range is 0.40-0.46 if we decide to
      add uncertainty later
    -

Data needs specific to NTD model
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Since the effect of folate intake on RBC folate is modeled as a
dose-response relationship, the model needs folate intake data as input.
Specifically, the model needs the following data, ideally stratified by
wealth quintile:

* Per capita total folate intake in baseline scenario (µg/day)
* Per capita intake of vehicle to be fortified (g/day)
* Folate concentration in the vehicle (µg/g)

The NTD model uses a "multiplication model" approach, not a
microsimulation, so we do not model individual variation in folate
intake. Thus, only the mean intake is needed, not the standard deviation
or other parameters of the intake distributions.

The NTD model also requires the following additional data inputs:

* Ratio of 2035 forecasted total fertility rate (TFR) to
  2023 TFR (using GBD population forecasts)
* Forecasted NTD deaths in 2035 (using GBD Foresight)
* Births and stillbirths by wealth quintile (from DHS)
* Relative risk of NTD death between different wealth quintiles
  (currently set to a placeholder of 1 in each quintile for all
  locations, meaning no disparity)

Hemoglobin and anemia via serum folate (Ethiopia only)
------------------------------------------------------

We make provisional estimates of the effect of folic acid fortification
on anemia in Ethiopia, where research suggests substantial anemia burden
is caused by folate deficiency [Andersen-2022]_. However, these
estimates are speculative; data are lacking about how dietary folate
contributes to anemia (the same study did not find a significant effect
of dietary folate intake). Due to the study's finding that children were
not impacted, we limited this model to non-pregnant people 15-50 years
old.

.. list-table:: Population restrictions for folate-deficiency anemia model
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
    - 15
    -
  * - Age group end
    - 50
    -
  * - Pregnant
    - False
    -

.. todo::
    Describe the details and data inputs of the folate anemia model.

Assumptions and limitations
+++++++++++++++++++++++++++

* The NTD model uses the average folate intake among consumers in each
  wealth quintile and does not account for how intake varies between
  women. This may bias the estimated impact, because the effect of
  folate on NTD risk isn't linear.

References
++++++++++

.. [Andersen-2022]
    Andersen CT, Tadesse AW, Bromage S, et al. Anemia Etiology in
    Ethiopia: Assessment of Nutritional, Infectious Disease, and Other
    Risk Factors in a Population-Based Cross-Sectional Survey of Women,
    Men, and Children. J Nutr. 2022;152(2):501-512.
    https://doi.org/10.1093/jn/nxab366

.. [Crider-2011]
    Crider KS, Bailey LB, Berry RJ. Folic acid food fortification-its
    history, effect, concerns, and future directions. Nutrients. 2011
    Mar;3(3):370-84. https://doi.org/10.3390/nu3030370. Epub 2011 Mar
    15. PMID: 22254102; PMCID: `PMC3257747
    <https://pmc.ncbi.nlm.nih.gov/articles/PMC3257747/>`_.

.. [Crider-2014]
    Crider KS, Devine O, Hao L, et al. Population red blood cell folate
    concentrations for prevention of neural tube defects: Bayesian
    model. BMJ. 2014;349:g4554. https://doi.org/10.1136/bmj.g4554

.. [Crider-2019]
    Crider KS, Devine O, Qi YP, Yeung LF, Sekkarie A, Zaganjor I, Wong
    E, Rose CE, Berry RJ. Systematic Review and Bayesian Meta-analysis
    of the Dose-response Relationship between Folic Acid Intake and
    Changes in Blood Folate Concentrations. Nutrients. 2019 Jan
    2;11(1):71. https://doi.org/10.3390/nu11010071. PMID: `30609688
    <https://pubmed.ncbi.nlm.nih.gov/30609688/>`_; PMCID: PMC6356991.

.. [Institute-of-Medicine-1998]
    Institute of Medicine (US) Standing Committee on the Scientific
    Evaluation of Dietary Reference Intakes and its Panel on Folate,
    Other B Vitamins, and Choline. Dietary Reference Intakes for
    Thiamin, Riboflavin, Niacin, Vitamin B6, Folate, Vitamin B12,
    Pantothenic Acid, Biotin, and Choline. Washington (DC): National
    Academies Press (US); 1998. 8, Folate. Available from:
    https://www.ncbi.nlm.nih.gov/books/NBK114318/

.. [Marchetta-2015]
    Marchetta CM, Devine OJ, Crider KS, Tsang BL, Cordero AM, Qi YP, Guo
    J, Berry RJ, Rosenthal J, Mulinare J, Mersereau P, Hamner HC.
    Assessing the association between natural food folate intake and
    blood folate concentrations: a systematic review and Bayesian
    meta-analysis of trials and observational studies. Nutrients. 2015
    Apr 10;7(4):2663-86. https://doi.org/10.3390/nu7042663. PMID:
    `25867949 <https://pubmed.ncbi.nlm.nih.gov/25867949/>`_; PMCID:
    PMC4425166.

.. [Tessema-2026]
    Tessema M, Nane D, Woldeyohannes M, Agbemafle I, McDonald CM, Arnold
    CD, Fereja M, Challa F, Martinez H, Tesfaye B, Tollera G, Arabi M,
    Brown KH; Collaborating Laboratories. Folic acid fortification of
    iodized salt improves the folate status of nonpregnant adult
    Ethiopian females and does not impair their iodine status: a
    community-based, household-randomized, dose-response trial. Am J
    Clin Nutr. 2026 Mar;123(3):101204.
    https://doi.org/10.1016/j.ajcnut.2026.101204. Epub 2026 Jan 27.
    PMID: `41611087 <https://pubmed.ncbi.nlm.nih.gov/41611087/>`_.


.. [#] Dietary folate equivalents (DFEs), defined in
    [Institute-of-Medicine-1998]_, account for differences in
    bioavailability of folate from food and from supplements or
    fortification: 1 µg food folate = 1 DFE, and 1 µg folic acid = 1.7
    DFE.
