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

.. sectnum::

.. _2026_concept_model_vivarium_gates_lsff:

=====================================
Large Scale Food Fortification (2026)
=====================================

.. contents::
  :local:

.. note::

    This concept model is unusually incomplete, as the 2026 iteration of
    the LSFF model started from the 2024 iteration, which was
    implemented quickly without standard documentation. We will be
    adding new sections to the documentation as needed for the current
    implementation.

Overview
++++++++

Concept model diagram
+++++++++++++++++++++

.. image:: fortification_concept_model_200dpi.drawio.png
  :alt: LSFF concept model diagram

Definitions
+++++++++++

Basic food fortification concepts
---------------------------------

fortificant
  A specific chemical form of a vitamin, mineral, or other micronutrient
  added to food or condiments to improve its nutritional value and
  combat deficiencies.

vehicle
  A common, widely consumed food product—such as salt, wheat flour,
  rice, or edible oil—that is used as a carrier to deliver added
  vitamins and minerals to a population.

fortifiable vehicle
  The subset of a vehicle for which it is feasible to add fortificants.
  This is usually the subset of the vehicle that is industrially
  produced, since fortification is usually feasible at any industrial
  production facility. For double fortified salt in particular, not all
  industrial production facilities are expected to be able to fortify
  with iron or folic acid (in addition to iodine), so the fortifiable
  salt is a proper subset even of the industrially produced salt.

Intervention pathways
---------------------

pathway
  The causal chain from fortification to its impact on a particular
  outcome. For example, iron fortification has several pathways leading
  to different health outcomes, such as iron → hemoglobin → anemia, and
  iron → birthweight → (child mortality).

Intervention pathways are depicted in the concept model diagram.
Different nutrients have different health outcomes, leading to distinct
pathways for each nutrient. Since the modeling strategy is dependent on
the pathway and hence the nutrient, it will be convenient to organize
certain parts of the documentation by nutrient.

.. _lsff_2026_effective_coverage_components:

Components of effective coverage
--------------------------------

When considering the coverage of food fortification, we are usually
interested in "effective coverage":

.. _lsff_2026_effective_coverage:

effective coverage
  The fraction of the population that eats a given vehicle that is
  fortified to standard.

.. admonition:: Assumptions and limitations regarding effective coverage

  * We assume that if the vehicle is fortified to standard, the
    micronutrients it contains will be bioavailable at the intended
    level, so that effective coverage measures the potential of
    fortification to impact population health.
  * *Intervention coverage* is usually defined as the fraction of people
    receiving an intervention among those who need it. "Those who need
    it" is not as obvious for food fortification as for other
    interventions we have modeled. We define the denominator of
    effective coverage as the whole population.
  * Effective coverage as defined here may not fully capture all the
    details necessary to specify the level of fortification in a
    population. In particular, it does not capture the fact that a
    person can eat some vehicle that is fortified and some vehicle that
    is not fortified. Nevertheless, we use effective coverage in the
    definition of "scenario" below to parameterize the level of
    fortification coverage in the population; we may refine this
    definition later as different parts of the model are documented in
    more detail.

Effective coverage can be factored into four separate measures, and it will
be useful to measure these separately:

.. _lsff_2026_coverage:

coverage
  The fraction of the population that consumes the vehicle, whether
  fortified or not.

.. _lsff_2026_consolidation:

consolidation (fortifiability)
  The fraction of the vehicle that is fortifiable (e.g., industrially
  produced).

.. _lsff_2026_fff:

fortified fraction of fortifiable (FFF)
  The fraction of fortifiable vehicle that is fortified, effectively
  or not.

.. _lsff_2026_effectiveness:

effectiveness
  The fraction of fortified vehicle that meets the fortification
  standard (i.e., the fortificant is bioavailable to the expected
  level).

With these definitions, it follows that

.. math::
    \text{effective coverage} = \text{coverage} \times \text{consolidation} \times \text{FFF} \times \text{effectiveness}.

The four components of effective coverage can be grouped in different
ways; we will sometimes use the following composite measures:

.. _lsff_2026_ffv:

fortified fraction of vehicle (FFV)
  The fraction of the vehicle that is fortified, effectively or not.

.. _lsff_2026_compliance:

compliance
  The fraction of fortifiable vehicle that meets the fortification
  standard.

With these definitions, it follows that

.. math::
    \text{FFV} = \text{consolidation} \times \text{FFF},
    \quad\text{and}\quad
    \text{compliance} = \text{FFF} \times \text{effectiveness},

and thus

.. math::
    \text{effective coverage}
    &= \text{coverage} \times \text{FFV} \times \text{effectiveness} \\
    &= \text{coverage} \times \text{consolidation} \times \text{compliance}.

.. note::

  Our current implementation (as of 2026-11-12) uses FFV to measure
  baseline fortification, so the first factorization is more relevant
  for the baseline scenario. On the other hand, GF gives us
  consolidation and compliance (both baseline estimates and
  projected/aspirational intervention levels), so the second
  factorization is more relevant for intervention scenarios, and we need
  to convert to FFV if we want to use GF's numbers in baseline. It may
  make things simpler (and less confusing) if we standardized our
  treatment of baseline and intervention data, factoring both into all
  four basic components of effective coverage.

Arms and scenarios
------------------

It will be helpful to group the fortification interventions across
locations, vehicles, and nutrients into "arms" and "scenarios":

arm
  A (location, vehicle) pair together with the fortificants (nutrients)
  added to that vehicle.

fortificant scenario
  The coverage, effectiveness, and concentration of one fortificant in
  one vehicle in a location. Described by the 5-tuple (location,
  fortificant, vehicle, concentration, effective coverage).

scenario
  A fortification state for an arm, covering all of its fortificants,
  with coverage, effectiveness and concentration values for each
  fortificant. It is made of one fortificant scenario per fortificant
  the vehicle carries. A scenario is described by the 3-tuple (location,
  vehicle, mapping of fortificants to (concentration, effective
  coverage) pairs).

We may refer to a scenario as a **vehicle scenario** to distinguish it
from a fortificant scenario. We report our final results by (vehicle)
scenario, totaling up the averted DALYs for all nutrients in each
vehicle for each location.

Scenarios
+++++++++

A **fortificant scenario** for the LSFF model is described by a 5-tuple:

.. math::
    \text{fortificant scenario} = (\text{location}, \text{fortificant}, \text{vehicle}, \text{concentration}, \text{effective coverage}).

The following table contains one bulleted entry for each fortificant
scenario we will model for the fortification intervention. It lists the
concentration of each fortificant (added nutrient) in each vehicle by
location, in units of micrograms per gram (µg/g), or equivalently, parts
per million (ppm). The corresponding coverage and effectiveness values
for the various scenarios will be defined in separate data files. The
table is organized by nutrient so that we can easily see how many
fortificant scenarios we will run on each pathway for that nutrient.

.. list-table:: Nutrient concentrations (µg/g) in each vehicle by location
    :header-rows: 1

    * - Location
      - Iron
      - Folic Acid
      - Vitamin A
      - Iodine
    * - Ethiopia
      -
      - * wheat (2.0)
        * salt (45)
      -
      -
    * - Nigeria
      - * wheat (40)
        * rice (40)
        * bouillon (1320)
      - * wheat (2.6)
        * rice (1.69)
        * bouillon (24)
        * salt (30)
      -
      -
    * - India
      - * wheat (35.25)
        * rice (42.5)
        * salt (975)
      - * wheat (0.1)
        * rice (1.3)
      -
      -
    * - Bangladesh
      - * wheat (55)
        * rice (60)
      - * wheat (2)
        * rice (1.7)
      -
      -

In addition to the intervention scenarios corresponding to the table
above, we will also model a *baseline scenario* for each arm,
representing the current fortification status of a vehicle in a
location, and sometimes a separate *zero scenario*, which represents a
counterfactual in which no fortification occurs. These will be used as
reference scenarios for evaluating the impact of the intervention
scenarios.

.. _lsff_2026_interventions:

Interventions
+++++++++++++

The fortification interventions are organized by nutrient and are listed
on the :ref:`LSFF interventions page <lsff_intervention_models>`:

* :ref:`Folic acid fortification <folic_acid_fortification>`
* :ref:`Iron fortification <iron_fortification>`

Data needs beyond GBD
+++++++++++++++++++++

The LSFF project is atypical among our simulation models in that it
requires a large number of data inputs beyond what we can get from GBD.

Certain data is needed for each fortificant scenario (including
intervention, baseline, and zero scenarios). This section lists these
common data needs, which can be broadly categorized as vehicle
consumption data or vehicle fortification data. All the data needs
depend on the location and vehicle (the arm). The following table lists
each data need and the additional variables it is (or may be) stratified
by.

Population stratifications:

* population (pregnant people, WBPRA, or all), or more
  generally,

  * age
  * sex
  * pregnancy status


.. list-table:: Non-GBD data needs
    :header-rows: 1

    * - Category
      - Data needed by model
      - Stratifications
      - Needed where
    * - `Effect sizes`_
      - * iron effect sizes
        * folic acid effect sizes
      - * vehicle
        * fortificant
        * population
      - The effect sizes for each nutrient are needed in all fortificant
        scenarios for that nutrient
    * - `Vehicle consumption data`_
      - * vehicle coverage (% of population)
        * vehicle intake per capita (g/day)

          * mean
          * standard deviation
      - * location
        * vehicle
        * population
        * wealth quintile
      - All fortificant scenarios
    * - `Folate consumption data`_
      - * mean folate intake per capita (µg/day)
      - * location
        * population
        * wealth quintile
      - Folate scenarios (see folate page)
    * - `Vehicle fortification data`_
      - * consolidation (% of vehicle)
        * FFF (% of fortifiable)
        * effectiveness (% of fortified)
        * nutrient concentration (ppm)
        * date when fortification started
      - * location
        * vehicle
        * fortificant
        * wealth quintile
      - All fortificant scenarios
    * - `Partial fortification coverage`_ data
      - * full fortification coverage
        * any fortification coverage
        * partial fortification coverage

          * mean
          * standard deviation
      - * location
        * vehicle
        * population
        * wealth quintile
      - Any fortificant scenario in which we have data about partial
        fortification coverage
    * - `Burden disparities by wealth quintile`_
      - * wealth quintile probabilities
        * disparities between wealth quintiles for the following
          measures:

          * hemoglobin concentration

            * mean
            * standard deviation
          * mean birth weight
          * maternal disorders incidence rate
          * births + stillbirths
          * neural tube defect deaths
      - * location
        * population
      - All locations except for those in which we don't have enough
        data to stratify by wealth quintile (see DHS page)

::

  wealth_quintile_probabilities/
  hemoglobin/mean_disparities/
  hemoglobin/sd_disparities/
  birth_weight_disparities/
  maternal_disorders_incidence_disparities

Note that not every possible stratification will apply to every data
need in a category, and whether we stratify or not depends on what data
we have available. The subsections below give some additional details
about the data needs in each category.

Observe that the table includes the four components (coverage,
consolidation, FFF, effectiveness) of :ref:`effective coverage
<lsff_2026_effective_coverage_components>`, which is usually the
quantity the model cares about. In addition to calculating effective
coverage from the quantities in the table, the parts of the model
implemented as microsimulations can also use "`partial fortification
coverage`_" data, described below.

Effect sizes
------------

Vehicle consumption data
------------------------

* Different parts of our model apply to different population groups. For
  example, the pregnancy simulation applies only to pregnant people, the
  neural tube defects model applies to women and birthing people of
  reproductive age (WBPRA), and the iron anemia model applies to all
  ages and sexes. So which population we need data for depends on the
  fortificant; see the individual :ref:`intervention pages
  <lsff_2026_interventions>` for more details on which ages and sexes
  are modeled in each pathway. If we can't find consumption data for the
  population group we're interested in, we may need to fill in this data
  based on data about a different population group.
* When consumption data is stratified by age in the data source, the age
  groups may not exactly match the age groups used in our model, in
  which case we may need to do additional processing to align them with
  our model's age groups.
* When consumption data is stratified by wealth quintile, our data
  processing code has the option to compare the quintile values to an
  overall value for the total population in order to check whether the
  quintile values are roughly consistent with the total.
* Some nutrient → outcome pathways use intake data while others do not.
  Whether intake data is needed depends on whether we use a
  dose-response model in the pathway or whether we have an effect size
  that only depends on a binary fortification variable indicating
  whether a vehicle is fortified or not. See the :ref:`intervention
  pages <lsff_2026_interventions>` for details about whether a
  particular pathway requires vehicle intake data.

Folate consumption data
-----------------------

Vehicle fortification data
--------------------------

* While it is theoretically possible for vehicle consolidation
  (fortifiability) to depend on the fortificant, in practice we
  generally assume that consolidation is a property of the vehicle
  itself, independent of the fortificant. Consolidation may, however,
  depend on wealth quintile if we have data that indicates how much
  fortifiable food people in different wealth quintiles are eating.
* We sometimes have data showing that FFV (fortified fraction of
  vehicle) varies by wealth quintile, which makes sense if people in
  different quintiles are getting their food from different sources. We
  could encode this difference by stratifying either consolidation or
  FFF (fortified fraction of fortifiable) by wealth quintile.
* In general, FFF may or may not vary by fortificant.
* Sometimes we have fortificant-specific data for effectiveness,
  and sometimes we don't. Typically, we will assume that effectiveness
  is independent of wealth quintile.
* Nutrient concentration obviously must depend on the fortificant, and
  it will never depend on wealth quintile.

Partial fortification coverage
------------------------------

As noted when we defined :ref:`effective coverage
<lsff_2026_effective_coverage_components>` above, effective coverage
does not capture the fact that people can eat some fortified vehicle and
some non-fortified vehicle. Since the Vivarium microsimulations model
individual people, these models can handle this situation directly if
given the following additional data:

* Full fortification coverage (% of vehicle consumers who consume only
  fortified vehicle)
* Any fortification coverage (% of vehicle consumers who consume any
  fortified vehicle)
* Partial coverage mean and SD (mean and SD of % of consumed vehicle
  that is fortified, for those where the vehicle they consume is
  partially fortified)

These data describe how the fortified fraction of the vehicle is spread
among consumers. The mean fraction of consumed vehicle that is fortified,
over all consumers, is

.. math::
    \text{full} + (\text{any} - \text{full})
    \times \text{partial coverage mean},

which plays the role of :ref:`FFV <lsff_2026_ffv>` in the baseline
effective coverage (ignoring differences in how much each consumer
eats). When we have no partial coverage data, we set any = full = FFV and
the partial mean to 0, so that each consumer eats either only fortified
or only unfortified vehicle. When we do have partial coverage data
(currently only for India rice, from HCES), they determine the baseline
FFV, and consolidation × FFF should be consistent with them. Intervention
scenarios do not use partial coverage data: the microsimulations add
consumers who eat only fortified vehicle until the FFV reaches the
intervention's consolidation × FFF.

Burden disparities by wealth quintile
-------------------------------------

Raw input data
++++++++++++++

Inputs from Gates Foundation
----------------------------

The Gates Foundation (GF) gives us a spreadsheet containing data they
would like us to use in the model. Some of these values we use as-is,
while some of them we prefer to get from the literature instead, using
the GF values as a cross-check, and some of them are redundant with GBD
or are incompatible with our modeling strategy, so we don't use them.
Here is a table summarizing the data that GF provides.

.. list-table:: Data provided by Gates Foundation, organized by our data strategy
    :header-rows: 1
    :widths: 20 30 40

    * - Data strategy
      - Data values
      - Notes
    * - Typically use GF values
      - * consolidation and compliance in 2026
        * consolidation and compliance in 2035
        * target nutrient concentrations for salt and bouillon
      - * The consolidation and compliance values for 2035 and the
          target nutrient concentrations are part of the intervention
          definition, so we always take these from GF.
        * We can sometimes find current consolidation and compliance
          values in the literature. In this case, we can cross-check
          what we find against the GF values, and we may prefer the
          literature values in some cases.
        * The consolidation and compliance values from GF depend only on
          the location and vehicle, not the nutrient. However, in some
          cases it may be better to use nutrient-specific values,
          particularly for current estimates.
        * These are all national estimates, not varying by subnational
          location.
        * None of these values are stratified by wealth quintile in the
          GF spreadsheet. If we have microdata available for a location
          (e.g., HCES in :ref:`India <lsff_2026_india_data>`), we may
          use it to stratify the GF data by wealth quintile (e.g., we
          multiply India consolidation by the proportion of vehicle
          purchased in each quintile to stratify by wealth, using the
          assumption that the consolidation numbers apply only to
          purchased vehicles).
    * - Typically use literature values
      - * coverage (same in baseline and intervention)
        * intake per-capita in g/day (mean only)
      - * The consumption data from GF often come from literature or
          data sources that we can obtain ourselves, so we prefer to do
          our own extraction rather than relying on their numbers.
        * Depending on the location and vehicle, GF may give us numbers
          stratified by wealth quintile and/or subnational location, or
          they may give us a single national number.
        * For intake per capita, GF only provides a point estimate, so
          we still need to get SDs from the literature even if we want
          to use the GF numbers.
    * - Not used
      - * consolidation and compliance in 2031
        * fraction of population with micronutrient deficiency (iron,
          folate, vitamin A, zinc)
        * fraction of population with inadequate micronutrient intake
          (iron, folate, vitamin A, zinc)
      - * GF gives us projected consolidation and compliance values for
          2031, but these are unused because they are only asking us to
          model the intervention in 2035.
        * Depending on the nutrient, the prevalence of micronutrient
          deficiencies is either redundant with GBD data or is
          incompatible with how GBD models the risk factor, so we are
          currently not using these data.
        * Our models do not take the prevalence of inadequate intake as
          an input, so these values are currently unused. However, we
          could potentially use the GF numbers as a validation check in
          some cases.
        * The numbers from GF are sometimes stratified by subnational
          location or wealth quintile and sometimes not.

Demographic and Health Surveys (DHS)
------------------------------------

We use DHS to stratify outcomes by wealth quintile and to get wealth quintile
probabilities.

.. toctree::
    :maxdepth: 1

    dhs_data

Country-specific data
---------------------

Each country has its own idiosyncratic data sources, so our strategy for
which data to get where varies by location. We describe the data
strategy for each location on its own page, listed below.

.. toctree::
    :maxdepth: 1
    :glob:

    country_data/*

Model runs
++++++++++

Model runs are tracked in an `Excel file on Sharepoint <model run
tracker_>`_.

.. _model run tracker:
  https://uwnetid.sharepoint.com/:x:/s/ihme_simulation_science_team/cQoOrjRm_7QbTYioFBGs8d1dEgUDWsuca0eF3vLtQ_GTtgm8Cg
