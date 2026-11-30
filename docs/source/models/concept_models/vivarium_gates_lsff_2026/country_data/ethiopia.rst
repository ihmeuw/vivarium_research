.. _lsff_2026_ethiopia_data:

=============
Ethiopia data
=============

.. contents::
  :local:

Overview
++++++++

Ethiopia implemented mandatory fortification of edible oil and wheat flour in
August 2024 [Tang-2025]_, with guidelines developed by the Ethiopian Food and
Drug Authority [EFDA-2025]_. Edible oil is fortified with vitamins A and D, and
wheat flour is fortified with thiamine, riboflavin, niacin, vitamin B6, folate,
vitamin B12 and zinc [Tang-2025]_.

In January 2026, the Ethiopian Public Health Institute (EPHI) introduced a
national program to fortify salt with both iodine and folic acid [EPHI-2026]_.

EFNS Baseline Survey 2021–2022
++++++++++++++++++++++++++++++

The Ethiopia Food and Nutrition Strategy (EFNS) Baseline Survey is a nationally
and sub-nationally representative survey run by EPHI [EFNS-2021]_. The protocol
covered over 16,000 households in all 10 regions and 2 city administrations
[Woldeyohannes-2023]_. Individual dietary intake of women aged 15 to 49 years
and children aged 6 to 59 months was collected by 24-hour recall
[Woldeyohannes-2023]_.

Data we use
+++++++++++

Coverage (share of people consuming the vehicle)
------------------------------------------------

The Gates Foundation provided the share of households consuming each
fortifiable (industrially processed) vehicle from preliminary results of the
EFNS 2021–2022 survey. The national values aren't stratified by wealth quintile,
sex, or age, so we use the same values for all population groups in our model.

Intake of the vehicle
---------------------

Mean intake is reported in grams per capita per day among women aged 15 to 49,
by wealth quintile. This covers the vehicle in any form, not only the
fortifiable (industrially processed) portion. We divide it by national
coverage to get intake among consumers, which is what the model uses:

.. math::

  \text{intake among consumers} = \frac{\text{per capita intake}}
  {\text{share consuming the vehicle}}

.. note::

  Some of these values differ substantially from the EFNS final report
  [EFNS-2021]_, possibly because they come from preliminary results.

.. note::

  The final report also gives grams per day among consumers for wheat and
  edible oil. These may be more accurate to use, since coverage only counts the
  fortifiable vehicle while intake counts the vehicle in any form.

The source of the standard deviation (SD) of intake differs by vehicle. For
salt, we use the SD from a 24-hour recall survey of adults in Addis Ababa
[Saje-2021]_ and apply it to all wealth quintiles. For wheat, we calculate a
coefficient of variation (CoV) from the Ethiopia National Food Consumption
Survey, which reports a median and an interquartile range (IQR) among consumers
of industrially processed wheat [Moges-2013]_. We apply the CoV to mean wheat
intake among consumers and convert it to an SD over all women. The SD varies by
wealth quintile because the mean does.

.. note::

  These SDs are calculated but not currently used in any of the modeled
  pathways for Ethiopia.

Assumptions and limitations
+++++++++++++++++++++++++++

Several assumptions above affect the results and should be kept in mind when
interpreting them:

- The NTD and anemia models use the average intake among consumers in each
  wealth quintile and don't account for how intake varies between women. This
  may bias the estimated impact, because the effect of folate on NTD risk isn't
  linear.
- Coverage is a household-level share, applied here to women of reproductive
  age. It is one national value applied to every wealth quintile, sex and age
  group, even though coverage likely differs across them.
- Intake is for the vehicle in any form, while coverage is only for the
  fortifiable (industrially processed) vehicle. Dividing per capita intake by
  coverage credits consumers of the fortifiable vehicle with unprocessed and
  homemade product as well.
- The salt SD comes from a survey of adults in Addis Ababa, not a national
  sample, and is applied to every wealth quintile.

References
++++++++++

.. [EFDA-2025]
  Ethiopian Food and Drug Authority (EFDA). April 2025 Newsletter. 2025.
  `<https://www.efda.gov.et/wp-content/uploads/2025/04/April-2025-newsletter.pdf>`_

.. [EFNS-2021]
  Ethiopian Public Health Institute (EPHI). Food and Nutrition Strategy
  Baseline Survey 2021–2022: Results Booklet. 2025.
  `<https://ephi.gov.et/wp-content/uploads/2025/07/FNS_baseline-booklet.pdf>`_

.. [EPHI-2026]
  Ethiopian Public Health Institute (EPHI). Ethiopia launches world-first salt
  fortification program to combat birth defects. 2026.
  `<https://ephi.gov.et/ethiopia-launches-world-first-salt-fortification-program-to-combat-birth-defects/>`_

.. [Moges-2013]
  Moges T. Ethiopia National Food Consumption Survey. 2013.
  `<https://www.researchgate.net/publication/315493613_Ethiopia_National_Food_Consumption_Survey>`_

.. [Saje-2021]
  Saje SM, et al. Dietary sodium and potassium intake: knowledge, attitude and
  behaviour towards dietary salt intake among adults in Addis Ababa, Ethiopia.
  Public Health Nutrition. 2021.
  `<https://doi.org/10.1017/S1368980020003663>`_

.. [Tang-2025]
  Tang K, et al. Potential contributions of edible oil and wheat flour
  fortification on reducing inadequate micronutrient intake in Ethiopia.
  Annals of the New York Academy of Sciences. 2025.
  `<https://doi.org/10.1111/nyas.70088>`_

.. [Woldeyohannes-2023]
  Woldeyohannes M, et al. Ethiopia National Food and Nutrition Survey to
  inform the Ethiopian National Food and Nutrition Strategy: a study protocol.
  BMJ Open. 2023.
  `<https://doi.org/10.1136/bmjopen-2022-067641>`_
