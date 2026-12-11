.. _2023_cause_hypertensive_disorders_of_pregnancy_mncnh:

======================================================================
Hypertensive disorders of pregnancy, including pre-eclampsia syndrome
======================================================================

Disease Overview
----------------

Hypertensive disorders of pregnancy are conditions that occur during pregnancy and are characterized by high blood pressure.
Pre-eclampsia syndrome is one underlying disease process associated with hypertension during pregnancy, and it is the main focus of this cause model.

Pre-eclampsia syndrome is dysfunction of multiple organs
that occurs during pregnancy and originates from placental stress.
The placenta becomes stressed when its blood supply can't keep up with its needs,
and it then releases harmful substances into the bloodstream.
The syndrome often causes no symptoms, but it can rapidly progress to severe illness,
causing seizures, stroke, and death of the pregnant person or fetus.
There are several diagnostic categories that describe how the syndrome is showing up:

* "Pre-eclampsia" (used as a diagnostic term and not for the overall syndrome) when there is high blood pressure (the syndrome affects the blood vessels) and at least one new sign of organ dysfunction.
* "Pre-eclampsia with severe features" when, in addition to the pre-eclampsia criteria, blood pressure reaches very high levels, certain signs of organ dysfunction become severe, or there are symptoms showing the brain is affected.
* "Eclampsia" when the syndrome causes seizures, which can occur with or without meeting the pre-eclampsia criteria.
* "HELLP" when the syndrome damages the liver and the blood's ability to clot, which can cause severe bleeding.

Because it can rapidly progress, the syndrome should be closely monitored
even when it causes no symptoms.
However, in practice in LMICs it is not always detected promptly due to a lack of healthcare utilization and testing in healthcare settings.
Two key signs of asymptomatic cases, blood pressure and proteinuria,
can be detected with a blood pressure cuff and urine dipstick respectively,
but others require a blood sample.

The only cure for the pre-eclampsia syndrome is delivery of the placenta,
and even then it can take days or weeks to resolve.
Until delivery, treatment focuses on preventing complications like stroke and seizures.

Most pre-eclampsia starts late in the third trimester, with median onset at 35-37 weeks gestation
and about a third of cases beginning before 34 weeks ([Magee_2019]_, Table 3).
Early-progressing and late-progressing pre-eclampsia syndrome tend to have different causes;
the former is more associated with abnormal placental development.

GBD 2023 Modeling Strategy
--------------------------

Hypertensive disorders of pregnancy is equivalent to the most-detailed cause ID 369 in GBD 2023,
which is primarily referred to as "maternal hypertensive disorders" but is also called "hypertensive disorders of pregnancy" in some places in the GBD methods appendix.
The cause has sequelae for *severe* pre-eclampsia and eclampsia, as well as long-term sequelae for both of those conditions,
but a single sequela covering both non-severe pre-eclampsia and gestational hypertension.

The case definition is as follows in the methods appendix:

#. **Hypertensive disorders of pregnancy** includes several
   subcategories:

   a. Gestational hypertension is the new onset of hypertension in a
      pregnant person after 20 weeks’ gestation, as defined by having a
      blood pressure measured >140/90 mmHg on more than one occasion.
   #. Preeclampsia is defined by hypertension [>140/90 mmHg] and
      proteinuria [≥0.3 g/l], with or without signs of end-organ damage.
   #. Severe preeclampsia is defined by preeclampsia with severe
      hypertension [>160/100 mmHg] or other signs of end organ damage
      [liver: low platelets, elevated liver enzymes, coagulation issues;
      kidney: elevated creatinine; central nervous system: headaches or
      visual disturbances], syndrome of hypertension, elevated liver
      enzymes, low platelets [HELLP syndrome]).
   #. Eclampsia is defined as hypertension and seizures, with or without
      proteinuria. This definition excludes chronic hypertension in a
      pregnant person (hypertension present prior to 20 weeks’
      gestation) unless superimposed preeclampsia develops.

GBD uses an older case definition of pre-eclampsia which absolutely requires proteinuria,
whereas more recent definitions (which informed the discussion in the overview section)
treat any sign of organ dysfunction as sufficient when co-occurring with hypertension.

GBD requires hypertension to be present in the eclampsia case definition.
Though the vast majority of people who have seizures
will have hypertension, eclampsia is often diagnosed by seizures alone (in the absence of another explanation for the seizures).

Cause Hierarchy
+++++++++++++++

The relevant portion of the GBD cause hierarchy is as follows:

- All causes (c_294) [level 0]

  - Communicable, maternal, neonatal, and nutritional diseases (c_295)

    - Maternal disorders and neonatal disorders (c_962)

      - Maternal disorders (c_366)

        - Maternal hypertensive disorders (c_369)

          - Severe pre-eclampsia (s_185)

          - Eclampsia (s_186)

          - Other hypertensive disorders of pregnancy (s_676)

          - Long term sequelae of severe pre-eclampsia (s_187)

          - Long term sequelae of eclampsia (s_677)

The sequelae are detailed in the following table:

.. list-table:: Sequelae of maternal hypertensive disorders
    :header-rows: 1
    :widths: 2 1 5 5

    * - Sequela
      - GBD ID
      - Health state and disability weight
      - Notes
    * - Severe pre-eclampsia
      - s_185
      - Moderate abdominal pain, tension-type headaches, mild motor plus cognitive impairment

        DW: 0.174 (0.120–0.239) 
      - 
    * - Eclampsia
      - s_186
      - Moderate abdominal pain and severe epilepsy

        DW: 0.602 (0.427–0.753)
      -
    * - Long term sequelae of severe pre-eclampsia
      - s_187
      - Tension-type headaches, mild motor plus cognitive impairment

        DW: 0.067 (0.041–0.103)
      -
    * - Long term sequelae of eclampsia
      - s_677
      - Tension-type headaches, mild motor plus cognitive impairment

        DW: 0.067 (0.041–0.103)
      -
    * - Other hypertensive disorders of pregnancy
      - s_676
      - Generic uncomplicated disease: worry and daily medication

        DW: 0.049 (0.031–0.072)
      -

Restrictions
++++++++++++

The following table describes any restrictions in GBD 2023 on the
effects of this cause (such as being only fatal or only nonfatal), as
well as restrictions on the ages and sexes to which the cause applies.

.. list-table:: GBD 2023 Cause Restrictions
   :widths: 15 15 20
   :header-rows: 1

   * - Restriction Type
     - Value
     - Notes
   * - Male only
     - False
     -
   * - Female only
     - True
     -
   * - YLL only
     - False
     -
   * - YLD only
     - False
     -
   * - YLL age group start
     - 10 to 14 (ID=7)
     -
   * - YLL age group end
     - 50 to 54 (ID=15)
     -
   * - YLD age group start
     - 10 to 14 (ID=7)
     -
   * - YLD age group end
     - 50 to 54 (ID=15)
     -

Vivarium Modeling Strategy
--------------------------

Summary of modeling strategy
++++++++++++++++++++++++++++

We only model hypertensive disorders of pregnancy among simulants who give (live or still) birth.
We will not model hypertensive disorders of pregnancy as a state machine
with dynamic state transitions like our typical cause models.
Rather, all "transitions" in the model will be modeled as decisions made during
a single timestep.
To obtain the decision probabilities,
we augment GBD data with literature values.

Due to a lack of data on progression of underlying disease, which is difficult to measure,
we model decisions of meeting the criteria of particular diagnostic categories.
Note that we are not modeling only those who are actually diagnosed; these decisions represent
whether those criteria are actually *met*, regardless of whether the individual is tested.
We assume that GBD (and other data sources) are representative of this underlying reality.

The diagnostic categories that we model are:

* Gestational hypertension at any point during pregnancy
* Pre-eclampsia at any point during pregnancy
* Severe pre-eclampsia (also known as "pre-eclampsia with severe features") at any point during pregnancy 
* Eclampsia at any point during pregnancy

Here is a Venn diagram of how these categories relate (vastly not to scale):

.. image:: hypertensive_disorders_of_pregnancy_venn_diagram.drawio.png

The severe pre-eclampsia category is a subset of the pre-eclampsia category.
Pre-eclampsia can occur with or without gestational hypertension, because
it requires high blood pressure but that high blood pressure can have begun before 20 weeks.
Eclampsia can occur with or without high blood pressure, but if it occurs with high blood pressure,
it always meets the severe pre-eclampsia criteria, because a seizure is a severe sign of organ dysfunction.

The X symbols mark regions/intersections that do exist in real life/are logically possible
given the diagnostic criteria, but that we do not model.
For simplicity we assume that eclampsia only occurs in the presence of pre-eclampsia,
and that pre-eclampsia only occurs in the presence of gestational hypertension.
Therefore, in our simulation the diagram is substantially simplified:

.. image:: hypertensive_disorders_of_pregnancy_venn_diagram_sim.drawio.png

We further categorize pre-eclampsia (and the categories nested within it) by the timing of its onset:
early-onset (onset before 34 weeks gestation) and late-onset (onset after 34 weeks gestation).
All the incidence and case fatality risks for the nested categories are stratified by the timing of pre-eclampsia onset.

Cause Model Diagram
+++++++++++++++++++

Although we're not modeling hypertensive disorders of pregnancy dynamically as a finite state
machine, we can draw an analogous directed graph that can be interpreted
as a (collapsed) decision tree rather than a state transition diagram.
The main difference is that the values on the transition arrows
represent decision probabilities rather than rates per unit time.

.. graphviz::

    digraph hypertensive_disorders_decisions {
        start
        end
        alive
        dead
        onset_decided [label = ""]

        start -> alive [label = "1 - ir_gestational_hypertension"]
        start -> gestational_hypertension [label = "ir_gestational_hypertension"]
        gestational_hypertension -> gestational_hypertension_without_pre_eclampsia [label = "1 - ir_pre_eclampsia"]
        gestational_hypertension -> pre_eclampsia [label = "ir_pre_eclampsia"]
        pre_eclampsia -> early_onset [label = "prob_early_onset"]
        pre_eclampsia -> late_onset [label = "1 - prob_early_onset"]
        early_onset -> onset_decided
        late_onset -> onset_decided
        onset_decided -> non_severe_pre_eclampsia [label = "1 - ir_severe_pre_eclampsia_{onset}"]
        onset_decided -> severe_pre_eclampsia [label = "ir_severe_pre_eclampsia_{onset}"]
        severe_pre_eclampsia -> severe_pre_eclampsia_without_eclampsia [label = "1 - ir_eclampsia_{onset}"]
        severe_pre_eclampsia -> eclampsia [label = "ir_eclampsia_{onset}"]
        severe_pre_eclampsia_without_eclampsia -> alive [label = "1 - cfr_severe_pre_eclampsia_{onset}"]
        severe_pre_eclampsia_without_eclampsia -> dead [label = "cfr_severe_pre_eclampsia_{onset}"]
        gestational_hypertension_without_pre_eclampsia -> alive [label = "1 - cfr_gestational_hypertension_{onset}"]
        gestational_hypertension_without_pre_eclampsia -> dead [label = "cfr_gestational_hypertension_{onset}"]
        non_severe_pre_eclampsia -> alive [label = "1 - cfr_non_severe_pre_eclampsia_{onset}"]
        non_severe_pre_eclampsia -> dead [label = "cfr_non_severe_pre_eclampsia_{onset}"]
        eclampsia -> alive [label = "1 - cfr_eclampsia_{onset}"]
        eclampsia -> dead [label = "cfr_eclampsia_{onset}"]
        alive -> end  [label = "1"]
        dead -> end  [label = "1"]
    }

.. list-table:: State Definitions
    :header-rows: 1

    * - State
      - Definition
    * - start
      - Parent simulant must have a live or stillbirth pregnancy as determined by the
        :ref:`pregnancy model
        <other_models_pregnancy_closed_cohort_mncnh>`
    * - gestational_hypertension
      - Parent simulant has gestational hypertension at some point during pregnancy
    * - pre_eclampsia
      - Parent simulant meets the pre-eclampsia diagnostic criteria at some point during pregnancy
    * - severe_pre_eclampsia
      - Parent simulant meets the diagnostic criteria for "pre-eclampsia with severe features" at some point during pregnancy
    * - gestational_hypertension_without_pre_eclampsia
      - Parent simulant has gestational hypertension at some point during pregnancy but never meets the criteria for pre-eclampsia.
        Simulants who pass through this state will have their most severe category set to "gestational hypertension".
    * - non_severe_pre_eclampsia
      - Parent simulant meets the pre-eclampsia diagnostic criteria at some point during pregnancy but never meets the criteria for "pre-eclampsia with severe features."
        Simulants who pass through this state will have their most severe category set to "non-severe pre-eclampsia".
    * - severe_pre_eclampsia_without_eclampsia
      - Parent simulant meets the diagnostic criteria for "pre-eclampsia with severe features" at some point during pregnancy but never has eclampsia.
        Simulants who pass through this state will have their most severe category set to "severe pre-eclampsia".
    * - eclampsia
      - Parent simulant has eclampsia at some point during pregnancy.
        Simulants who pass through this state will have their most severe category set to "eclampsia".
    * - alive
      - Parent simulant did not die of pre-eclampsia syndrome
    * - dead
      - Parent simulant died of pre-eclampsia syndrome
    * - end
      -

.. list-table:: Transition Probability Definitions
    :widths: 1 5 20
    :header-rows: 1

    * - Symbol
      - Name
      - Definition
    * - ir_gestational_hypertension
      - incidence risk of gestational hypertension
      - The probability that a pregnant simulant develops gestational hypertension at some point during pregnancy
    * - ir_pre_eclampsia
      - incidence risk of pre-eclampsia
      - The probability that a pregnant simulant who has gestational hypertension develops pre-eclampsia at some point during pregnancy
    * - prob_early_onset
      - probability that an incident case of pre-eclampsia is early-onset
      - The probability that a pregnant simulant who develops pre-eclampsia at any point during pregnancy, develops it before 34 weeks of gestation
    * - ir_severe_pre_eclampsia_early_onset
      - incidence risk of severe pre-eclampsia (inclusive of eclampsia) for early-onset pre-eclampsia
      - The probability that a pregnant simulant who has early-onset pre-eclampsia develops severe pre-eclampsia (including eclampsia) at some point during pregnancy
    * - ir_severe_pre_eclampsia_late_onset
      - incidence risk of severe pre-eclampsia (inclusive of eclampsia) for late-onset pre-eclampsia
      - The probability that a pregnant simulant who has late-onset pre-eclampsia develops severe pre-eclampsia (including eclampsia) at some point during pregnancy
    * - ir_eclampsia_early_onset
      - incidence risk of eclampsia from severe pre-eclampsia for early-onset pre-eclampsia
      - The probability that a pregnant simulant who has early-onset severe pre-eclampsia develops eclampsia at some point during pregnancy
    * - ir_eclampsia_late_onset
      - incidence risk of eclampsia from severe pre-eclampsia for late-onset pre-eclampsia
      - The probability that a pregnant simulant who has late-onset severe pre-eclampsia develops eclampsia at some point during pregnancy
    * - cfr_gestational_hypertension
      - case fatality risk for gestational hypertension
      - The probability that a simulant with gestational hypertension (and not pre-eclampsia or eclampsia) dies of it
    * - cfr_non_severe_pre_eclampsia_early_onset
      - case fatality risk for non-severe early-onset pre-eclampsia
      - The probability that a simulant with non-severe early-onset pre-eclampsia dies of it
    * - cfr_non_severe_pre_eclampsia_late_onset
      - case fatality risk for non-severe late-onset pre-eclampsia
      - The probability that a simulant with non-severe late-onset pre-eclampsia dies of it
    * - cfr_severe_pre_eclampsia_early_onset
      - case fatality risk for severe early-onset pre-eclampsia
      - The probability that a simulant with severe early-onset pre-eclampsia (and not eclampsia) dies of it
    * - cfr_severe_pre_eclampsia_late_onset
      - case fatality risk for severe late-onset pre-eclampsia
      - The probability that a simulant with severe late-onset pre-eclampsia (and not eclampsia) dies of it
    * - cfr_eclampsia_early_onset
      - case fatality risk for eclampsia from early-onset pre-eclampsia
      - The probability that a simulant with eclampsia from early-onset pre-eclampsia dies of it
    * - cfr_eclampsia_late_onset
      - case fatality risk for eclampsia from late-onset pre-eclampsia
      - The probability that a simulant with eclampsia from late-onset pre-eclampsia dies of it

Probabilities
+++++++++++++

Due to our modeling strategy of nesting all hypertensive disorders of pregnancy within gestational hypertension, the incidence risk of gestational hypertension is calculated as follows:

.. math::

    \begin{aligned}
    \text{ir\_gestational\_hypertension} &= \frac{\text{hypertensive disorders of pregnancy cases}}{\text{births}} \\
        &= \frac{\text{hypertensive disorders of pregnancy cases} \div \text{person-time}}
            {\text{births} \div \text{person-time}} \\
        &= \frac{\text{incidence\_c369}}{\text{birth\_rate}}
    \end{aligned}

In the initial version of this model, we will use a dummy value of 0.5 for ir_pre_eclampsia,
ir_severe_pre_eclampsia, and ir_eclampsia.

In the initial version, we will set

.. math::
  \text{cfr\_gestational\_hypertension} = \\
  \text{cfr\_non\_severe\_pre\_eclampsia} = \\
  \text{cfr\_severe\_pre\_eclampsia} = \\
  \text{cfr\_eclampsia} = \\
  \frac{\text{csmr\_c369}}{\text{incidence\_c369}}

.. todo::
  Replace these dummy values for incidence, and inform differential mortality with data.

Data Tables
+++++++++++

The following table shows the data needed from GBD and elsewhere for these
calculations.

.. note::

    All quantities pulled from GBD in the following table are for a
    specific year, sex, age group, and location unless otherwise noted
    (e.g., SBR). Our simulation only includes pregnant women of
    reproductive age, so the sex will always be female. However, even
    though all of our simulants will be pregnant, we still pull each
    quantity for *all* females in a given year, age group, and location,
    because this is the default behavior of GBD. Since we are using the
    same total population in all the denominators, the person-time will
    cancel out in the above calculations to give us the probabilities we
    want.

.. list-table:: Data values and sources
    :header-rows: 1

    * - Variable
      - Definition
      - Value or source
      - Note
    * - incidence_c369
      - incidence rate of hypertensive disorders of pregnancy
      - como
      - Use the :ref:`total population incidence rate <total population
        incidence rate>` directly from GBD and do not rescale this
        parameter to susceptible-population incidence rate using
        condition prevalence. Total population person-time is used in
        the denominator in order to cancel out with the person-time in
        the denominators of birth_rate and csmr_c369.
    * - csmr_c369
      - hypertensive disorders of pregnancy cause-specific mortality rate
      - deaths_c369 / population
      - Note that deaths / (average population for year) = deaths / person-time
    * - deaths_c369
      - count of deaths due to hypertensive disorders of pregnancy
      - codcorrect
      -
    * - population
      - average population in a given year
      - get_population
      - Specific to age/sex/location/year demographic group. Numerically
        equal to person-time for the year.
    * - birth_rate
      - birth rate (live or still)
      - (1 + SBR) ASFR
      - Units are total births (live or still) per person-year
    * - ASFR
      - Age-specific fertility rate
      - get_covariate_estimates: covariate_id=13
      - Assume lognormal distribution of uncertainty. Units in GBD are
        live births per person, or equivalently, per person-year.
    * - SBR
      - Stillbirth to live birth ratio
      - get_covariate_estimates: covariate_id=2267
      - Parameter is not age specific and has no draw-level uncertainty.
        Use mean_value as location-specific point parameter.

Validation Criteria
+++++++++++++++++++

Pre-simulation data checks:

* All transition probabilities are between 0 and 1.
* ir_pre_eclampsia, ir_severe_pre_eclampsia, and ir_eclampsia are 0.5.

.. todo::
  Update when dummy values are replaced.

.. todo::
  For any literature values that get saved in the artifact, we will want to check that the mean and uncertainty (confidence interval, standard error, etc.) match extracted values,
  and approximately match extracted values after subsampling to our modeled draws.

From observed outputs:

* The simulation's incidence risk (cases divided by pregnancies) of *any* level of hypertensive disorders of pregnancy
  should be approximately equal to the GBD 2023 incidence risk of the hypertensive disorders of pregnancy cause (incidence rate divided by pregnancy incidence rate), for each age group and draw.
* The simulation's mortality risk (hypertensive disorders of pregnancy deaths divided by pregnancies) should be approximately equal to GBD 2023 hypertensive disorder mortality risk per pregnancy (CSMR divided by pregnancy incidence rate), for each age group and draw.
* The simulation's incidence risk (cases divided by pregnancies) of each severity level of hypertensive disorders of pregnancy should be approximately half (0.5) of the incidence risk of the previous level, for each age group and draw.
* The simulation's mortality risk (deaths divided by pregnancies) of each severity level of hypertensive disorders of pregnancy should be approximately half (0.5) of the mortality risk of the previous level, for each age group and draw.

.. todo::
  Update when dummy values are replaced.

.. todo::
  We will want to validate that the ratios between the different severity levels match ratios we extract (if we extract ratios), or more generally that our data on severity split is respected by the simulation.
  We will do this for both incidence and mortality, once real data are being used.

Limitations
-----------

* We do not currently model disability/morbidity/YLDs due to hypertensive disorders of pregnancy, despite GBD modeling this.
* We model pre-eclampsia as only occurring when gestational hypertension diagnostic criteria are met, but in practice pre-eclampsia can occur without meeting those criteria (when the required hypertension is not *new* after 20 weeks gestation).
* We only model eclampsia that occurs when pre-eclampsia diagnostic criteria are met, which excludes seizures that occur without high blood pressure (often called "atypical eclampsia").
* We use GBD pre-eclampsia incidence for our pre-eclampsia incidence, despite GBD nominally excluding cases that have organ dysfunction but not proteinuria (which we want to capture).

References
----------

.. [Magee_2019]
  Magee, Laura A., et al. "The incidence of pregnancy hypertension in India, Pakistan, Mozambique, and Nigeria: a prospective population-level analysis." PLoS medicine 16.4 (2019): e1002783.