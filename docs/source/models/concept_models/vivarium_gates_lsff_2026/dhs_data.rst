.. _lsff_2026_dhs_data:

==========================================
Demographic and Health Surveys (DHS) data
==========================================

.. contents::
  :local:

Overview
++++++++

The Demographic and Health Surveys (DHS) Program has run nationally
representative household surveys in low- and middle-income countries since
the mid-1980s, with standardized questionnaires across countries and years
[DHS-Program-Description]_ [DHS-Survey-Types]_. The surveys interview women of
reproductive age (15–49) and collect information on all household members
[DHS-Program-Description]_. Core topics such as fertility, maternal and child
health, and nutrition appear in every round [DHS-Program-Description]_. Some
data, such as hemoglobin measurements and maternal deaths, are not collected
in every survey round [DHS-Program-Description]_. Each household gets a
wealth index built from its assets and living conditions, which we can use
to stratify outcomes by wealth quintile [DHS-Wealth-Index]_.

We use DHS to get wealth-stratified outcomes, working from microdata whenever
possible. These outcomes capture how hemoglobin, maternal outcomes, birth
weight and fertility differ across wealth quintiles. We apply those
differences to GBD values in the models.

Surveys used
------------

- **India 2015–2016 microdata.** The 2019–2021 survey would have been heavily
  affected by COVID, and the 2023–2024 microdata is not yet available.
- **Nigeria 2023–2024 microdata.**
- **Ethiopia 2016 microdata.** None of the more recent surveys include
  hemoglobin data.
- **Exception:** fertility disparities (NTD model) use the published reports
  from India 2019–2021, Nigeria 2018 and Ethiopia 2016. See
  :ref:`lsff_2026_dhs_fertility_disparities`.

.. note::

  We currently use the same survey for the different DHS variables needed for
  each country. We may change this in a future model to use different survey
  years for each variable, based on availability of data. This could help
  with making sure we use the most recent data where appropriate (instead of
  being limited by variable availability).

.. _lsff_2026_dhs_wealth_quintile_probabilities:

Wealth quintile probabilities
+++++++++++++++++++++++++++++

We calculate the share of people in each wealth quintile, stratified by
pregnancy status, sex and age group.

These probabilities do two jobs:

- **Distributing the population across wealth quintiles.** In the
  population-level models (NTD and non-pregnant anemia), the GBD population
  is multiplied by these probabilities to get population counts by quintile.
  In the pregnancy microsimulation, each simulant is randomly assigned a
  quintile using the same probabilities.
- **Stratifying GBD values by wealth quintile.** This covers hemoglobin (mean
  and SD) in the pregnancy sim and the non-pregnant anemia model. It also
  covers maternal disorders incidence and maternal hemorrhage incidence in
  the pregnancy sim. The DHS disparities set the pattern across quintiles.
  The wealth quintile probabilities then rescale that pattern so the average
  across quintiles still matches GBD.

.. _lsff_2026_dhs_hemoglobin_disparities:

Hemoglobin disparities
++++++++++++++++++++++

DHS measures hemoglobin in only two populations: children under 5 and women
ages 15–49, who we split into pregnant and non-pregnant using self-reported
pregnancy status. For these groups, we calculate altitude-adjusted hemoglobin
(weighted mean and standard deviation) by wealth quintile. Our models need
hemoglobin for all ages and both sexes, so we fill in the rest from these
values. The women's values are used for all women 15+. Men 15+ are assumed to
be the same as non-pregnant women. Ages 5–15 are a 50/50 average of the child
and non-pregnant adult values.

We only use the DHS values for the relative differences between wealth
quintiles. The hemoglobin levels themselves come from GBD.

We use the 2011 WHO altitude adjustment for all countries. The Nigeria
2023–2024 survey also has values using the 2024 WHO adjustment, but we don't
use them. We do this so that all three countries use the same adjustment,
since the older surveys predate the 2024 guidelines and don't include the
new-guideline variables.

.. note::

  GBD 2023 has updated to the new guidelines for altitude adjustment. GBD
  has never used a smoking adjustment, which is part of both old and new WHO
  guidelines; however, smoking is extremely uncommon among pregnant people in
  all three countries, so this is not a major issue.

These disparities are used by the pregnancy sim and the non-pregnant anemia
model.

.. _lsff_2026_dhs_maternal_disorders_disparities:

Maternal disorders incidence disparities
++++++++++++++++++++++++++++++++++++++++

These disparities are used in the pregnancy sim, which models the effects of
iron fortification. We don't model iron fortification in Ethiopia, so we only
calculate them for Nigeria and India. The method differs between the two
countries.

- **Nigeria:** maternal deaths come from the sibling survival module. Women
  aged 15–49 are asked about each of their siblings, including whether they
  are alive and, for sisters who died, whether the death happened while
  pregnant, during delivery or within 6 weeks after delivery.
- **India:** maternal deaths come from the household questionnaire, which
  asks about household members who died recently and whether a death
  happened during pregnancy or childbirth.

In both cases we calculate the maternal mortality ratio (maternal mortality
rate divided by general fertility rate), stratified by wealth quintile. It is
used as a relative multiplier on GBD maternal disorders incidence and
maternal hemorrhage incidence in the pregnancy sim.

.. _lsff_2026_dhs_birth_weight_disparities:

Birth weight disparities
++++++++++++++++++++++++

We calculate weighted mean birth weight, stratified by wealth quintile. It is
used as a multiplier in the child sim (maternal characteristics component).

.. note::

  Birth weight is only recorded for babies who were weighed at birth, which
  mostly happens in health facilities. Coverage is lower in the lower wealth
  quintiles, so their estimates rely more on facility births, which may not
  be typical of the quintile. We reviewed the results and judged them
  reasonable to use based on the trend of disparities, but they should be
  treated with caution. Using imputation could result in a bigger disparity
  gradient, and may be implemented in a future model.

.. _lsff_2026_dhs_fertility_disparities:

Fertility disparities (not microdata)
+++++++++++++++++++++++++++++++++++++

For these disparities we use published reports instead of microdata.
Specifically, we use the perinatal mortality table in the DHS reports to
calculate births and stillbirths by wealth quintile. The NTD model uses these
values to split total births and stillbirths (from GBD) across wealth
quintiles.

.. todo::

  Should we recalculate these values from microdata in the data_prep folder?

References
++++++++++

.. [DHS-Program-Description]
  The DHS Program. Guide to DHS Statistics: Description of the Demographic
  and Health Surveys Program.
  `<https://dhsprogram.com/data/Guide-to-DHS-Statistics/index.htm#t=Description_of_The_Demographic_and_Health_Surveys_Program.htm>`_

.. [DHS-Survey-Types]
  The DHS Program. Demographic and Health Surveys (DHS).
  `<https://dhsprogram.com/methodology/Survey-Types/DHS.cfm>`_
