.. _2023_hemoglobin_exposure:

======================================
Hemoglobin Risk Exposure
======================================

.. contents::
   :local:
   :depth: 2

Risk Exposure Overview
----------------------

Hemoglobin is a protein found in red blood cells. Hemoglobin contains iron and helps to facilitate the transporation of oxygen throughout the body. Hemoglobin concentration for an individual can be assessed via a blood test.

Risk Exposures Description in GBD
---------------------------------

In GBD, estimation of the hemoglobin exposure distribution serves two purposes:

1. To estimate the prevalence envelope of the anemia impairment (and to perform anemia causal attribution). This is done for all age/sex groups and data is stored as several modelable entities:
  
  * Modelable entity 28669, "Mean hemoglobin for risk modelling", which is about the pregnant population.
  * Modelable entity 27596, "Mean hemoglobin (g/L - BRINDA elevation adjusted) - STGPR" which is about the non-pregnant population,
    and is copied as-is from modelable entity 10487, "Mean Hemoglobin (g/L, elevation adjusted) - Custom modelable entity".
  * Modelable entity 28870, "Standard deviation of hemoglobin for risk modelling", which applies to both pregnant and non-pregnant populations,
    and is copied as-is from modelable entity 10488, "Standard Deviation of Hemoglobin (g/L, survey elevation adjusted)".

2. To serve as the risk exposure estimate of the hemoglobin risk factor. The hemoglobin *risk factor* only affects pregnancy-related outcomes in GBD, so the exposure is only combined with
   relative risk for the pregnant population.
   As a result, the exposure mean stored in the risk factor (REI ID 376) is from modelable entity 28869, "Mean hemoglobin for risk modelling".
   The description of the GBD 2023 model marked "best" for this entity states that it is specific to the pregnant population, though it includes estimates for all ages/sexes (the non-WRA estimates are presumed to be non-pregnant exposures).

.. note::
  
  Before GBD 2023, hemoglobin exposure mean among the pregnant population was not estimated directly. It was estimated by applying a "pregnancy adjustment factor" to the hemoglobin exposure mean among the non-pregnant population.

.. note::

  See `this notebook <https://github.com/ihmeuw/vivarium_research_mncnh_portfolio/pull/179>`__ that demonstrates the risk exposure data for the low hemoglobin risk factor is consistent with the MEID for hemoglobin exposure data among the pregnant population.

  More details on the risk exposure model can be found in the anemia impairment portion of the GBD 2023 methods appendix.

  Finally, the :ref:`risk effects document for the low hemoglobin risk factor can be found here <2023_hemoglobin_effects>`.

The values for hemoglobin exposure differ between release ID 16 (main GBD 2023 release) and release ID 33 (GBD 2023 special publications).
We have received a recommendation from the anemia modeling team to use release ID 33.

Unfortunately, the new shared function :code:`get_model_estimates` is unable to pull MEIDs 27596 or 28870 for release ID 33
because the relevant estimates were not "translated" to the new "point estimate, reduced draws" (PERD) format.
For more information about this, see `this helpdesk ticket <https://help.ihme.washington.edu/servicedesk/customer/portal/5/CCMHD-25003>`__.
We have pulled these estimates from the corresponding MEIDs 10487 and 10488.
However, we found that 10488 did not exactly match 28870; after correspondence with the anemia modeling team
we believe this was due to an error in the copying process and that 10488 is to be preferred.
However, note that this does mean we may have some slight discrepancies from the exposure used to calculate PAFs,
since that was derived from MEID 28870.

Vivarium Modeling Strategy
--------------------------

Hemoglobin exposure will be modeled as a continuous exposure that follows an ensemble distribution parameterized by a mean and standard deviation. Simulants should be assigned a hemoglobin propensity value (random value between 0 and 1) that does not change throughout their lifetime and will be used to determine their specific hemoglobin exposure at any time by comparing it to the population distribution of hemoglobin specific to the simulant's current age and pregnancy status. If individual simulants are tracked across pregnant and non-pregnant states in the same simulation, their hemoglobin exposure propensity should remain constant throughout these transitions, but the exposure distribution used to determine their individual exposure will change between pregnant and non-pregnant exposures accordingly. More specifically, an individual simulant's hemoglobin exposure value will be determined by taking the percent point function (PPF) for their propensity value of the relevant population hemoglobin exposure distribution.

.. todo::

  Determine if we want hemoglobin exposure propensity to be correlated with any other risks for the MNCNH model, such as BMI and/or hypertensive disorders

Restrictions
++++++++++++

.. list-table:: GBD 2023 Risk Exposure Restrictions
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
     - Pregnant population ONLY
   * - Age group start
     - age_group_id=7
     - Starts at age 10
   * - Age group end
     - age_group_id=15
     - Ends at age 55

Assumptions and Limitations
+++++++++++++++++++++++++++

- We assume that there are no natural variations in hemoglobin exposure throughout the duration of pregnancy. This is unrealistic as hemoglobin is typically depleted over the course of a pregnancy, especially without intervention.

.. todo::

  Add more assumptions and limitations, especially as we receive documentation from GBD modeling 

Data Description Tables
+++++++++++++++++++++++

.. list-table:: Distribution Parameters
  :widths: 15, 30, 10
  :header-rows: 1

  * - Parameter
    - Value
    - Note
  * - Exposure mean
    - For pregnant simulants: modelable_entity_id=28669 :code:`get_model_estimates(release_id=33, modelable_entity_id=28669)`.
      For non-pregnant simulants: modelable_entity_id=10487 :code:`get_model_estimates(release_id=33, modelable_entity_id=10487)`.
    - Expressed in grams per liter
  * - Exposure standard deviation
    - modelable_entity_id=10488 :code:`get_model_estimates(release_id=33, modelable_entity_id=10488)`
    - Expressed in grams per liter
  * - Ensemble distribution weights
    - Found at :code:`/ihme/epi/risk/ensemble/_weights/low_hgb.csv`
    - 40% gamma, 60% mirror gumbel
  * - XMIN
    - 40
    - Expressed in grams per liter
  * - XMAX
    - 150
    - Expressed in grams per liter

Validation Criteria
+++++++++++++++++++

- Population mean hemoglobin among the simulated pregnant population should validate to the exposure value for REI 376 in the baseline scenario

- The hemoglobin standard deviation among the simulated pregnant population should validate to the exposure SD value for REI 376 in the baseline scenario

- Prior to implementation of any hemoglobin-affecting interventions, hemoglobin exposures should not change at the individual level over the course of pregnancy.

References
----------