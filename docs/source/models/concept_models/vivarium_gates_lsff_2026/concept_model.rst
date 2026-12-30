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

  **Current implementation (as of 2026-12-18).** When we have only
  :ref:`compliance <lsff_2026_compliance>` data, we split it equally
  between FFF and effectiveness (FFF = effectiveness =
  :math:`\sqrt{\text{compliance}}`) in both baseline and intervention
  scenarios. The square roots are currently rounded to 2 decimal places.
  We have decided to stop rounding them, once the new data pipeline
  reproduces the current model inputs. We store the components
  differently in the two kinds of scenario:

  * **Baseline:** Consolidation and FFF are combined into a single FFV
    value, and effectiveness is stored separately. For GF data, the FFV
    is GF's *current* consolidation times :math:`\sqrt{\text{current
    compliance}}`. Baseline data can also come from other sources, e.g.,
    an FFV measured in a survey, together with an assumed effectiveness.
  * **Intervention:** Consolidation, FFF, and effectiveness are stored
    separately, using GF's projected 2035 values. Our only consolidation
    input (which the data tables call "fortifiability") holds the 2035
    value. So in practice it is an intervention parameter, not a
    property of the vehicle, and the current consolidation appears only
    inside the baseline FFV.

  Effective coverage depends only on the product consolidation ×
  compliance, so how we split compliance between FFF and effectiveness
  does not change the effective coverage of either scenario. The split
  matters only for checking that the intervention fortifies at least as
  much of the vehicle as the baseline does (intervention FFV ≥ baseline
  FFV).

  We propose to store consolidation, FFF, and effectiveness separately
  for the baseline and for every intervention scenario (coverage is the
  same in all scenarios). Each data source would be converted to these
  components in a single step that works the same way for every
  scenario. Baseline and intervention data would then be directly
  comparable, and we could check data from different sources against
  each other, as described :ref:`below
  <lsff_2026_effective_coverage_consistency>`.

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

Common data needed in all scenarios
+++++++++++++++++++++++++++++++++++

Certain data is needed for each fortificant scenario (including
intervention, baseline, and zero scenarios). This section lists these
common data needs, which can be broadly categorized as vehicle
consumption data or vehicle fortification data. All the data needs
depend on the location and vehicle (the arm). The following table lists
each data need and the additional variables it is (or may be) stratified
by.

.. list-table:: Data needs for each fortificant scenario
    :header-rows: 1
    :widths: 20 40 40

    * - Category
      - Data needed by model
      - Additional stratifications
    * - Vehicle consumption data
      - * coverage (% of population)
        * intake per capita (g/day)

          * mean
          * standard deviation
      - * population (pregnant people, WBPRA, or all), or more
          generally,

          * age
          * sex
        * wealth quintile
    * - Vehicle fortification data
      - * consolidation (% of vehicle)
        * FFF (% of fortifiable)
        * effectiveness (% of fortified)
        * nutrient concentration (ppm)
      - * fortificant
        * wealth quintile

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

Partial fortification coverage
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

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
  different quintiles are getting their food from different sources.
  When it does, we decide which component the variation belongs to,
  consolidation or FFF (fortified fraction of fortifiable), based on what
  causes it. We also decide whether the intervention scenarios keep it,
  since their components come from different data. For example, if
  poorer households buy less industrially processed vehicle, the
  variation is in consolidation, and an intervention that fortifies all
  industrially processed vehicle would keep it. If poorer households buy
  unfortified brands of an industrially processed vehicle, the variation
  is in FFF, and an intervention that fortifies all brands would remove
  it.

  *Example (data as of 2026-12):* NFCMS reports that the FFV of bouillon
  in Nigeria ranges from 0.52 in the poorest quintile to 0.70 in the
  richest. Bouillon is essentially all industrially produced (GF's 2035
  consolidation is 1.0), so this variation is in FFF, and the
  intervention, with the same FFF in every quintile, removes it. Because
  we currently assume a baseline effectiveness of 0 for bouillon, the
  variation does not change baseline effective coverage.
* When a source gives only compliance, we split it equally between FFF
  and effectiveness, so that each equals
  :math:`\sqrt{\text{compliance}}`, without rounding. We record this
  split as an explicit choice for each scenario, with its reason, rather
  than as an unstated default, so that it can be replaced when we have
  better data, such as a survey FFV (see :ref:`below
  <lsff_2026_combining_fortification_data>`).
* In general, FFF may or may not vary by fortificant.
* Sometimes we have fortificant-specific data for effectiveness,
  and sometimes we don't. Typically, we will assume that effectiveness
  is independent of wealth quintile.
* Nutrient concentration obviously must depend on the fortificant, and
  it will never depend on wealth quintile.

.. _lsff_2026_effective_coverage_consistency:

Checking fortification data for consistency
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Data sources rarely report the four components of effective coverage
directly. Instead, each source reports some combination of them. For
example:

* The Gates Foundation (GF) reports consolidation and compliance, both
  current and projected.
* Household surveys such as Nigeria's NFCMS report the fraction of
  vehicle samples that are fortified, which estimates FFV.
* GFDx reports a "percent fortified," which may be either FFV or FFF,
  depending on whether the denominator is all of the vehicle or only the
  industrially processed vehicle. We need to check the denominator for
  each value we use.

When two or more sources describe the same fortificant scenario, we can
check whether they agree. If they do, we can combine them to get better
estimates of the individual components.

All four components are fractions in :math:`[0, 1]`, and FFV and
compliance are products of them. This implies:

.. math::
    \text{FFV} &\le \min(\text{consolidation}, \text{FFF}), \\
    \text{compliance} &\le \min(\text{FFF}, \text{effectiveness}),
    \quad\text{and} \\
    \text{consolidation} \times \text{compliance} &\le \text{FFV}.

In particular, if both FFV and compliance are known, then

.. math::
    \text{FFV} \le \text{consolidation} \le \min\left(1,\ \frac{\text{FFV}}{\text{compliance}}\right).

If FFV, consolidation, and compliance are all known, then the split of
compliance is determined by the data rather than by assumption:

.. math::
    \text{FFF} = \frac{\text{FFV}}{\text{consolidation}},
    \quad
    \text{effectiveness} = \frac{\text{compliance}}{\text{FFF}},

and the data are consistent only if both of these values lie between
compliance and 1. Because our model assumes that an intervention only
adds fortification, we also need intervention FFV ≥ baseline FFV and
intervention effective coverage ≥ baseline effective coverage. When
applying these checks, make sure the values being compared refer to
the same year, so we don't compare current values with projected ones.

Examples (data as of 2026-12):

* **Nigeria wheat (iron):** GF gives consolidation 1.0 and current
  compliance 0.63. NFCMS gives 0.447 as the fraction of wheat flour with
  any level of fortification (an FFV). These values require
  consolidation ≤ 0.447 / 0.63 ≈ 0.71, which contradicts GF's
  consolidation of 1.0. Equivalently, they would imply FFF = 0.447,
  which is less than compliance, and that is impossible. The sources
  may define "fortified" differently or refer to different years, or
  one of them may be wrong. Our model currently uses GF's values (FFV
  0.79, effectiveness 0.79).
* **Ethiopia wheat:** GF gives current consolidation 0.60 and
  compliance 0.40. GFDx reports 65% fortified. If this were an FFV, it
  would imply FFF = 0.65 / 0.60 > 1, so it must instead be a fraction
  of industrially milled flour (an FFF), or else refer to a different
  year. If it is an FFF, then effectiveness = 0.40 / 0.65 ≈ 0.62, and
  FFV = 0.60 × 0.65 = 0.39. This is close to what the equal split gives
  (FFF = effectiveness ≈ 0.63, FFV ≈ 0.38), and effective coverage is
  the same either way.

.. _lsff_2026_combining_fortification_data:

Combining fortification data from different sources
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Here are some ways to use all the available data for a fortificant
scenario, including when the sources disagree:

* **Use the extra data to determine the split.** When FFV, consolidation,
  and compliance are all available, use the formulas above to compute
  FFF and effectiveness instead of splitting compliance equally.
* **Estimate the components jointly.** Taking logarithms turns products
  into sums, e.g., :math:`\log \text{FFV} = \log \text{consolidation} +
  \log \text{FFF}`. Each source then gives a noisy measurement of a sum
  of the log components. We can estimate the components by weighted
  least squares on the log scale, with the constraint that each
  component is at most 1. Alternatively, we can fit a small Bayesian
  model with Beta priors on the components, which also gives us
  uncertainty draws. We can give more weight to sources we consider
  more reliable, such as direct measurements, and less weight to
  modeled values or values from a different year. As an illustration,
  fitting the three Nigeria wheat values above with equal weights
  gives consolidation ≈ 0.89, FFF ≈ 0.56, and effectiveness = 1 (at
  its upper bound). This implies effective coverage among vehicle
  consumers of ≈ 0.50, compared with 0.79 × 0.79 ≈ 0.62 in the current
  model.
* **Stratify consistently.** When fortification data are stratified by
  wealth quintile, the quintile values should be consistent with the
  national value. We also need to decide which component the variation
  between quintiles belongs to:

  * If it belongs to consolidation (e.g., because poorer households buy
    less industrially processed food), the variation carries over to
    the intervention scenarios.
  * If it belongs to FFF, the intervention removes it once FFF reaches
    its target level.
* **Record the resolution.** When sources conflict, record which values
  we used and why, as we already do for other data decisions.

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
