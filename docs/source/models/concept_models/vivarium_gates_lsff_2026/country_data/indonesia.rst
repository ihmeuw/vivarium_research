.. _lsff_2026_indonesia_data:

==============
Indonesia data
==============

.. contents::
  :local:

Overview
++++++++

Indonesia mandates fortification of salt with iodine, cooking oil with vitamin
A, and wheat flour with several micronutrients, including iron and folic acid.
The Ministry of Industry sets the standards that regulate these fortified
vehicles, including the nutrient concentration levels for each vehicle, through
the Indonesian National Standard (SNI). Rice fortification is voluntary and not
mandated, due to limitations with fortification [UNICEF-Indonesia-LSFF-2024]_.

Data we use
+++++++++++

Coverage
--------

SUSENAS is Indonesia's National Socio-Economic Survey, run twice a year by
BPS-Statistics Indonesia. :ref:`Coverage <lsff_2026_coverage>` values come from
the Consumption Expenditure of Population of Indonesia March 2025 report, which
records which foods households consumed in the past week [BPS-SUSENAS-2025]_.
The coverage values are not stratified by wealth quintile, sex, or age group, so
we use the same coverage values for all populations in our model.

.. note::

  The values for wheat differ between the SUSENAS March 2025 report and the
  Gates Foundation sheet. One possible reason is that the Gates Foundation
  provides a single number for wheat flour together with wheat flour products,
  while the SUSENAS report separates wheat flour from individual wheat flour
  products. In Indonesia, retail flour is only a small part of the wheat eaten;
  most wheat is consumed as noodles, bread, biscuits, and fried foods. Without
  the microdata to look at all of these wheat products, we can't get an
  accurate number of households eating wheat flour and its products from this
  report. As a result, the SUSENAS coverage value is lower than the value the
  Gates Foundation provided.

Usual intake of the vehicle
---------------------------

Mean
~~~~

The Landscape Analysis of Large-Scale Food Fortification in Indonesia reviews
the state of large-scale fortification of salt, wheat flour, palm cooking oil,
and rice, and reports values on national intake of these vehicles
[UNICEF-Indonesia-LSFF-2024]_. Mean intake values are derived from the total
vehicle requirement divided by the population. The values reported in the
landscape analysis are not stratified by wealth quintile, sex, or age group, so
we use the same mean vehicle intake values for all populations in our model.

.. note::

  The mean vehicle intake value for wheat reported in the landscape analysis is
  lower than the value reported by the Gates Foundation.

Standard deviation
~~~~~~~~~~~~~~~~~~

The landscape analysis doesn't report standard deviations of vehicle intake. We
have two options for estimating the distribution from other sources.

1. **Coefficient of variation (CoV) from a proxy country.** We use the CoV for
   each vehicle from another modeled country whose coverage and intake are
   similar to Indonesia's. Indonesia is most similar to
   :ref:`India <lsff_2026_india_data>` for rice and to
   :ref:`Ethiopia <lsff_2026_ethiopia_data>` for wheat. Although these
   countries are the closest match, intake of both vehicles is much higher in
   Indonesia than in the proxy countries. This option assumes that the
   distribution of intake for each vehicle is similar in Indonesia and the
   proxy country.

2. **2014 Total Diet Study.** The Total Diet Study (Studi Diet Total) reported
   consumption data, including means and standard deviations
   [MoH-SDT-2014]_. The data were collected over 10 years ago, and so using
   this option assumes that the distribution of intake hasn't changed since
   then.

Folate intake
-------------

Dietary folate intake values come from [Hu-2026]_, which analyzes data from the
Global Dietary Database, a project that standardizes global estimates of food,
beverage, and nutrient intake using compiled individual-level data. The article
reports dietary folate values from 2018 for women aged 15 to 49, stratified by
age group.

Fortification
-------------

We normally use values provided by the Gates Foundation for our baseline
fortification inputs, including fortifiability, but the Gates Foundation doesn't
provide a fortifiability value for rice in Indonesia.

The Food Fortification Initiative (FFI) was established in 2002 and helps
country leaders plan, implement, and monitor fortification of industrially
milled wheat flour, maize flour, and rice [FFI-Indonesia]_. FFI publishes data
through country profiles, an annual report, and the Global Fortification Data
Exchange (GFDx). FFI provides values for:

- the :ref:`fraction of the vehicle produced in industrial mills
  (fortifiability) <lsff_2026_consolidation>`
- the :ref:`fraction of industrially milled vehicle that is fortified (FFF)
  <lsff_2026_fff>`
- the concentration of nutrients added through fortification

These values are based on information from industry reports, country staff,
national partners, milling associations, nongovernmental organizations, the
private sector, and UN agencies [FFI-Methodology-2023]_. The exact source used
for a specific country's values is unknown.

.. note::

  The FFI fortifiability value for wheat matches the value provided by the
  Gates Foundation, which suggests the FFI value for rice may be similarly
  representative.

References
++++++++++

.. [BPS-SUSENAS-2025]
  Badan Pusat Statistik (BPS-Statistics Indonesia). Pengeluaran untuk Konsumsi
  Penduduk Indonesia Maret 2025 / Consumption Expenditure of Population of
  Indonesia March 2025 (Vol. 29, No. 02; Katalog 3201004; Nomor Publikasi
  04200.25012; ISSN 1979-6242). Jakarta: BPS-Statistics Indonesia; 2025.
  `<https://www.bps.go.id/en/publication/2025/10/10/755ea866289ba29e5104e58d/consumption-expenditure-of-population-of-indonesia-march-2025.html>`_

.. [FFI-Indonesia]
  Food Fortification Initiative. Indonesia country profile. Atlanta, GA: Food
  Fortification Initiative; 2025. Retrieved 16 December 2026.
  `<https://ffinetwork.org/indonesia-3/>`_

.. [FFI-Methodology-2023]
  Food Fortification Initiative. How we get our data (country profile database
  methodology). Atlanta, GA: Food Fortification Initiative; 2023.
  `<https://ffinetwork.org/?p=46883>`_

.. [Hu-2026]
  Hu Y, Lin Z, Chen Q, Yu M, Li M, Wei D, Sun Y, Zhang R, Hou L, Wang B, Wu J.
  Global, regional, and national trends in dietary folate intake among women of
  reproductive age during 1990–2018: insights from the Global Dietary Database.
  Nutrition Journal. 2026.
  `<https://doi.org/10.1186/s12937-026-01389-5>`_

.. [MoH-SDT-2014]
  Ministry of Health, Indonesia. Studi Diet Total: Survei Konsumsi Makanan
  Individu Indonesia 2014. Jakarta: Health Research and Development Agency;
  2014.
  `<https://repository.badankebijakan.kemkes.go.id/id/eprint/4741/1/Laporan_SDT2014.pdf>`_

.. [UNICEF-Indonesia-LSFF-2024]
  UNICEF Indonesia and Ministry of National Development Planning (BAPPENAS).
  Landscape Analysis of Large-Scale Food Fortification in Indonesia (K.
  Codling, consultant). Jakarta: UNICEF Indonesia; 2024. Funded by the Bill &
  Melinda Gates Foundation through RISING 2.0.
  `<https://www.unicef.org/indonesia/media/21006/file/Landscape%20analysis%20large-scale%20food%20fortification.pdf>`_
