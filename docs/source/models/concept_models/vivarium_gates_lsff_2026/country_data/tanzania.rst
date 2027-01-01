.. _lsff_2026_tanzania_data:

=============
Tanzania data
=============

.. contents::
  :local:

Overview
++++++++

Tanzania has mandated fortification of cooking oil, wheat flour and maize flour
since 2011 [TFDA-FFR-2011]_ [Issa-Zacharia-2024]_. The Tanzania Bureau of
Standards' 2024 regulations require wheat and maize flour to be fortified with
iron, zinc, vitamin B12 and folate, refined edible oil with vitamin A, and salt
with iodine [TBS-FFR-2024]_.

National Panel Survey 2020–2021 (Wave 5)
++++++++++++++++++++++++++++++++++++++++

The National Panel Survey (NPS) is a nationally representative longitudinal
household panel run by the National Bureau of Statistics (NBS) as part of the
World Bank Living Standards Measurement Study [NBS-NPS-Wave5-Report]_
[NBS-NPS-Wave5]_. NPS Wave 5 collected data from December 2020 to January 2022
and had a sample size of 4,709 households [GHDx-NPS-Wave5]_ [NBS-NPS-Wave5]_.
The survey recorded consumption of 60 key items or item groups using a 7-day
food recall [NBS-NPS-Wave5]_.

.. note::

  Data collection for NPS Wave 5 occurred during the COVID-19 pandemic, which may have
  disrupted the price of goods and impacted household consumption. NPS Wave 4 occurred
  from 2014 to 2015, which is now over 10 years old, and a Wave 6 has not been implemented yet.
  It may be useful to conduct more thorough investigation of the impact of COVID-19 on NPS Wave 5
  to determine if it would be the best source to use.

Household Budget Survey 2017–2018
+++++++++++++++++++++++++++++++++

The Household Budget Survey (HBS) is a cross-sectional household budget survey
run by NBS to measure consumption, expenditure, and poverty [NBS-HBS-2018]_.
The survey had a sample size of 9,465 households and collected food data using
a household diary recording daily consumption and expenditure over 14 days
[NBS-HBS-2018-Report]_ [NBS-HBS-2018]_.

.. note::

  The HBS only collected data for the Mainland and excluded Zanzibar
  [NBS-HBS-2018]_. Additionally, [Ameye-2021]_ found that 14-day recalls
  underestimate nutrient consumption compared with personal-diary benchmarks,
  while a 7-day recall performed better. 

Data needs
++++++++++

Coverage and vehicle intake
---------------------------

:ref:`Coverage <lsff_2026_coverage>` can be calculated using microdata from either survey 
as the share of households consuming the vehicle in the survey recall 
period, and can be stratified by
:ref:`wealth quintile <lsff_2026_tanzania_wealth_quintile>`. 

Both surveys measure household intake in grams per day. Household quantity can be
divided by the household's total
:ref:`adult female equivalents (AFE) <lsff_2026_tanzania_afe>` to give household intake
per AFE. Individual intake can then be calculated by taking the household's intake per AFE multiplied by the
person's own AFE weight. This method assumes food is
shared within the household in proportion to energy needs. Mean and standard
deviation (SD) calculations can be stratified by wealth quintile, age group, 
and sex using the microdata from either survey. The SD reflects variation between
households, because the distribution is built from household-level intake and
then scaled to individuals.

Folate intake
-------------

Dietary folate intake is estimated for women of reproductive age, using natural
dietary folate from food. The estimate starts from the household's reported
food quantities, which are converted to grams and matched to a food
composition table to get each food's natural folate content. The folate
supplied to the household is divided by its total AFE to give intake per AFE,
and each woman's intake is that value multiplied by her own AFE weight. This
approach follows the methodology in [Goto-2024]_.

Stratifications
---------------

Results are stratified by wealth quintile, which is built from each survey's
household assets, and by age group and sex. Age and sex differences in
individual intake come from two sources: each person's own AFE weight, and
differences in the households that people of a given age and sex live in, for
example if young children are concentrated in poorer or larger households.

.. _lsff_2026_tanzania_wealth_quintile:

Wealth quintile
~~~~~~~~~~~~~~~

Neither the NPS nor the HBS contains a wealth quintile, so we build one from
each survey's own household data using the method the DHS uses for its wealth
index [DHS-Wealth-Index]_. Housing and asset information, such as housing
materials, water and sanitation, cooking fuel and durable goods, is converted
to yes or no indicators, and principal component analysis combines them into a
single wealth score for each household. Separate urban and rural scores are
placed on a national scale with a regression step, as the DHS does. Households
are then ranked and cut into quintiles using household size multiplied by the
survey weight, so that each quintile holds about 20% of the population, and
every household member takes the household's quintile.

.. _lsff_2026_tanzania_afe:

Adult female equivalents (AFE)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

AFE weights put household food quantities on a per-person scale. Each person's
weight is their daily energy requirement relative to a reference woman who is
non-pregnant, non-lactating and aged 18–29.9 years, based on age and sex, using
FAO/WHO/UNU energy requirement equations and average body weights by age and
sex, as in [Goto-2024]_ [FAO-WHO-UNU-2004]_. Women who are the mother of a
child under 24 months receive an additional 500 kcal a day as a proxy for
lactation. A household's AFE is the sum of its members' weights. Household
intake divided by household AFE gives intake per AFE, and an individual's
intake is that value multiplied by their own AFE weight, assuming food is
shared in proportion to energy needs. The same weights are used for dietary
folate intake among women of reproductive age.

References
++++++++++

.. [Ameye-2021]
  Ameye H, De Weerdt J, Gibson J. Measuring macro- and micronutrient
  consumption in multi-purpose surveys: evidence from a survey experiment in
  Tanzania. Food Policy. 2021;102:102042.
  `<https://doi.org/10.1016/j.foodpol.2021.102042>`_

.. [FAO-WHO-UNU-2004]
  FAO, WHO, UNU. Human energy requirements: Report of a Joint FAO/WHO/UNU
  Expert Consultation, Rome, 17–24 October 2001. FAO Food and Nutrition
  Technical Report Series 1. Rome: FAO; 2004.
  `<https://www.fao.org/3/y5686e/y5686e00.htm>`_

.. [GHDx-NPS-Wave5]
  Global Health Data Exchange (GHDx). Tanzania National Panel Survey
  2020–2022. Retrieved 22 December 2026.
  `<https://ghdx.healthdata.org/record/tanzania-national-panel-survey-2020-2022>`_

.. [Goto-2024]
  Goto R, Mlambo L, Segovia De La Revilla L, et al. Estimating food
  consumption, micronutrient intake and the contribution of large-scale food
  fortification to micronutrient adequacy in Tanzania. Public Health
  Nutrition. 2024;27(1):e230.
  `<https://doi.org/10.1017/S136898002400199X>`_

.. [Issa-Zacharia-2024]
  Issa-Zacharia A, Mareni GB. Compliance level and stability of micronutrients
  in fortified maize flour in Tanzania. International Journal of Food Science.
  2024;2024:7746750.
  `<https://doi.org/10.1155/2024/7746750>`_

.. [NBS-HBS-2018]
  National Bureau of Statistics (Ministry of Finance and Planning), Tanzania.
  Household Budget Survey 2017–2018. Ref: TZA_2017_HBS_v01_M.
  `<https://microdata.nbs.go.tz/index.php/catalog/30>`_ and
  `<https://catalog.ihsn.org/catalog/9248>`_

.. [NBS-HBS-2018-Report]
  National Bureau of Statistics, Tanzania. Household Budget Survey 2017–18:
  Key Indicators Report.
  `<https://www.nbs.go.tz/uploads/statistics/documents/en-1705504261-2017_18_HBS_Key_Indicators_Report_Engl.pdf>`_

.. [NBS-NPS-Wave5]
  National Bureau of Statistics (Ministry of Finance and Planning), Tanzania.
  National Panel Survey 2020–21, Wave 5. Ref: TZA_2020_NPS-R5_v02_M. World
  Bank Microdata Library.
  `<https://microdata.worldbank.org/catalog/5639/>`_ (data dictionary:
  `<https://microdata.worldbank.org/catalog/5639/data-dictionary>`_; also
  `<https://catalog.ihsn.org/catalog/11160>`_)

.. [NBS-NPS-Wave5-Report]
  National Bureau of Statistics, The United Republic of Tanzania. National
  Panel Survey Wave 5, 2020–2021.
  `<https://www.nbs.go.tz/nbs/takwimu/nps/wave5/NPS_Wave_5.pdf>`_

.. [TBS-FFR-2024]
  Tanzania Bureau of Standards. The Standards (Food Fortification) Regulations,
  2024. Government Notice No. 904, published 15 November 2024.
  `<https://www.tbs.go.tz/uploads/publications/en-1753258602-The%20Standards%20%28Food%20Fortification%29%20Regulations%20904%20ENGLISH.pdf>`_

.. [TFDA-FFR-2011]
  Tanzania Food, Drugs and Cosmetics (Food Fortification) Regulations, 2011.
  UNEP Law and Environment Assistance Platform (LEAP). Retrieved 22 December
  2026.
  `<https://leap.unep.org/en/countries/tz/national-legislation/tanzania-food-drugs-and-cosmetics-food-fortification-regulations>`_
