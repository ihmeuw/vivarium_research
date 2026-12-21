.. _data:

===================================
Understanding and Pulling GBD Data
===================================

Global Burden of Disease (GBD) Study data is a fundamental data source for our simulation models. 
Understanding what data is available in the GBD and what modeling processes produced it is a 
difficult task. Some helpful resources for understanding the GBD study are listed below: 

- IHME onboarding trainings
- GBD capstone papers and their methods appendices, such as:
   
   - `The GBD 2019 Demographics Capstone Paper <https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(20)30977-6/fulltext>`_
   - `The GBD 2019 Causes Capstone Paper <https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(20)30925-9/fulltext>`_
   - `The GBD 2019 Risk Factors Capstone Paper <https://doi.org/10.1016/S0140-6736(20)30752-2>`_

- `The GBD compare tool <https://vizhub.healthdata.org/gbd-compare/>`_, which allows you to visualize GBD estimates
- `GBD ID viewer <https://shiny.ihme.washington.edu/connect/#/apps/1cbf4a06-bfe9-4896-9028-9f4d23cc75c6/access>`_
- `GBD risk factors toolbox <https://shiny.ihme.washington.edu/content/13/>`_
- Your simulation science team members!
- Talking to GBD modelers directly

Pulling GBD Data using *Shared Functions*
-----------------------------------------

IHME central computation maintains functions for accessing GBD data, referred to as "Shared Functions." `The main HUB page for shared functions can be found here <https://hub.ihme.washington.edu/display/SF/Shared+Functions+Home>`_

Note that there is a central computation maintained conda environment that is guaranteed to have the latest version of all GBD shared functions, called :code:`gbd_env`, as described on the Shared Functions HUB page. 

- Note that archived GBD rounds (for example, GBD 2017) may require archived GBD environments to access or may not be accessible at all.

- Also note that while the :code:`gbd_env` environment is guaranteed to have the most up to date versions of shared functions, it is unlikely to include additional packages you may want to use, which is a downside of using this environment.

If you wish to use your own environment and add shared functions to that environment, you may do so using :code:`pip`, but you will need to add *artifactory.ihme.washington.edu* as a trusted host in you :code:`~/.pip/pip.conf` file first, `as described on this HUB page <https://hub.ihme.washington.edu/spaces/SF/pages/140542425/Current+GBD+environment>`_. See :ref:`the computing onboarding resource page <computing>` for more information on managing conda environments. 

The packages most relevant to pulling GBD data using shared functions include :code:`db_queries` and :code:`ihme_cc_get_estimates`.

Overview of :code:`db_queries`
+++++++++++++++++++++++++++++++++

`Documentation for db_queries can be found here. <https://scicomp-docs.ihme.washington.edu/db_queries/current/index.html>`__

Some particularly helpful functions in :code:`db_queries` include:

- :code:`get_ids`: Returns a list of GBD IDs for any entities in GBD (age groups, locations, causes, etc.)
- :code:`get_population`: Returns population size estimates
- :code:`get_covariate_estimates`: Returns mean value and uncertainty interval for GBD covariates

Overview of :code:`ihme_cc_get_estimates`
+++++++++++++++++++++++++++++++++++++++++

`Documentation for ihme_cc_get_estimates can be found here. <https://scicomp-docs.ihme.washington.edu/ihme_cc_get_estimates/current/index.html>`__

:code:`ihme_cc_get_estimates` is used to pull either summary or draw-level estimates from most parts of GBD.
Only population estimates and covariate estimates are available through :code:`db_queries`; everything else lives here.

Draws (as opposed to summaries) are not always automatically aggregated from the most detailed estimates (for instance, to the national level in a country with subnational locations, or to sex_id=3/"both" sexes combined).

The two main functions are :code:`get_model_estimates` and :code:`get_machinery_estimates`.
"Model" estimates refer to the outputs of GBD modeling done by the relevant research team.
"Machinery" estimates are derived through central GBD processes ("machinery") run by central computation.

The main thing you need to pull model estimates is a modelable entity ID (MEID).
Machinery estimates will typically be associated with a cause or risk factor ID.
The available machinery sources and the estimates they provide are described on the `get_machinery_estimates documentation page here <https://scicomp-docs.ihme.washington.edu/ihme_cc_get_estimates/current/machinery/available_machinery.html>`__.

Handling GBD versioning
++++++++++++++++++++++++

In most cases, we pull best GBD results for a given "release" or publication cycle by passing a :code:`release_id` to the shared functions call.
You can find the appropriate :code:`release_id` for a given GBD round on `this HUB page <https://hub.ihme.washington.edu/spaces/GBDdirectory/pages/171583888/Releases+rounds+and+versioning>`__.

In some circumstances, you may be required to specify a :code:`version_id`, :code:`compare_version_id`, and/or :code:`status` when pulling GBD results from certain GBD rounds. The HUB space for a given GBD round is a good resource on where to obtain this information, but do not hesitate to open a helpdesk ticket to inquire or confirm whether you are using appropriate versioning IDs for your GBD shared functions call.

Decomposition steps
~~~~~~~~~~~~~~~~~~~

.. note::

   Starting with GBD 2023, decomposition steps are no longer in use. This section is only relevant to pulling older GBD rounds,
   and can be removed once these are no longer reachable with shared functions.

Decomposition (or "decomp") steps are a versioning scheme used in some GBD rounds that allowed updates to GBD results based on iterative updates to certain parts of the computation process. For instance, the first step may be equivalent to the prior GBD round in all aspects except for an updated demographic model; the second step may be equivalent to the prior steps, but with updated risk exposures; and so on. This process allowed GBD researchers to evaluate how individual components of the many changes included in a GBD round advancement influenced the main results of the GBD study, rather than updating the entire pipeline at once.

When pulling GBD data from GBD rounds that used decomp step versioning, you are required to specify a :code:`decomp_step` value in your shared functions call. 

Unfortunately, the steps are not necessarily equivalent between GBD rounds. For this reason, we advise consulting the HUB space specific to the GBD round you are interested in, which often contains information about that round's "Decomposition rules."

For reference, `the decomposition rules for GBD 2021 can be found here <https://hub.ihme.washington.edu/display/GBD2020/GBD+2020+Decomposition+analysis>`_

Pulling GBD Data using *Vivarium Inputs*
----------------------------------------

There are two main packages within the Vivarium software framework that are especially useful for interacting with GBD data: `gbd_mapping <https://vivarium.readthedocs.io/projects/gbd-mapping/en/latest/index.html>`_ and `vivarium_inputs <https://vivarium.readthedocs.io/projects/vivarium-inputs/en/latest/index.html>`_.

Both of these packages translate ID numbers used in GBD to human-readable text.

Overview of :code:`gbd_mapping`
+++++++++++++++++++++++++++++++

:code:`gbd_mapping` provides a convenient way to access all of the metadata associated with a given GBD entity (ex: diarrheal diseases cause or child growth failure risk factor), but does not return any estimates associated with that entity (ex: prevalence or relative risks).

Overview of :code:`vivarium_inputs`
++++++++++++++++++++++++++++++++++++++++++++++

:code:`vivarium_inputs` provides simplified functions to query GBD data and reformats the data to be compatible with the data structure required for building Vivarium Artifact objects. :code:`vivarium_inputs` generally returns data for the most up-to-date *complete* GBD round/release and does not allow for user-specification of prior rounds/releases -- ask the software engineers if you have questions about which GBD round/release is active in :code:`vivarium_inputs` at any given time. Additionally, if there is any doubt as to which GBD versioning is being returned by a given :code:`vivarium_inputs` call, you can utilize :code:`get_raw_data`, which will return full data including GBD versioning IDs for a given call.

`For documentation on Vivarium Inputs, click here <https://vivarium.readthedocs.io/projects/vivarium-inputs/en/latest/index.html>`_.

Some important notes and considerations not included in the documentation above are listed below:

   - All data returned is filtered to 500 draws (draw 0 through 499), even if more draws are available
   - Returns data for all most-detailed age groups and sexes - if any such data is missing in GBD, NaNs will be filled with zeros
   - Returns *default* version IDs within GBD system
   - Returns data specific to most recent *published* year unless user specifies to return all available years 

      - Note: will return data specific to 2021 for GBD 2021, despite estimates being available for 2022 because the 2022 year was not published as part of GBD 2021
      - Note: for non-log-linear relative risks, GBD returns data for a single year only. In these cases, vivarium inputs will return that data and label it as 2021 data (even if GBD does not claim it to be specific to 2021 - notably, however, relative risks in GBD do not vary by year)

.. note::

   The above notes and considerations were written in May of 2024. Updates to vivarium inputs may affect these notes and they should be updated accordingly.

.. list-table:: Notable default behavior of get_measures
   :header-rows: 1

   *  - Measure
      - Data returned
      - Note
   *  - :code:`'incidence'`
      - GBD_incidence / (1 - GBD_prevalence)
      - By default, get_measures automatically converts GBD's "population-level incidence rates" to "susceptible population incidence rates" using the GBD estimate of prevalence. Note that if a model is using an alternative value for prevalence, this rescaling should be done separately using that prevalence value.
   *  - :code:`'raw_incidence_rate'`
      - GBD_incidence
      - 
   *  - :code:`'cause_specific_mortality'`
      - GBD_death_count / GBD_population_counts
      - 
   *  - :code:`'excess_mortality'`
      - cause_specific_mortality / GBD_prevalence
      - By default, get_measures calculates excess mortality rates in accordance with the GBD estimate of prevalence. If a model is using an alternative value for cause prevalence, excess mortality rates should likely be calculated separately using that prevalence value.

Applied examples
-----------------

.. todo::

   Link notebook that shows examples of using these functions.

Considerations of each approach
----------------------------------

Generally, GBD shared functions offer greater flexibility in querying GBD data than Vivarium Inputs, but require specification of detailed IDs that are not human-readable and require translation with get_ids. Vivarium Inputs offers less flexibility in favor of the convenience of returning a human-readable version of the most relevant data for running Vivarium simulations and compatibility with required Vivarium Artifact formatting. Therefore, GBD shared functions may be the code base to use when taking deep dives into GBD data, and Vivarium Inputs when preparing GBD data for Vivarium simulations. Some additional specific considerations about the differences between the two options are summarized in the table below.

.. list-table::
   :header-rows: 1

   *  - Topic
      - GBD Shared Functions
      - Vivarium Inputs
   *  - GBD round
      - Able to specify any GBD round/release; useful for noting and comparing major changes between rounds
      - Returns most recent complete GBD round/release only
   *  - DALYs
      - Returns YLD, YLL, DALY estimates
      - Does not return YLD, YLL, or DALY estimates
   *  - Metrics
      - Returns counts, rates, and prevalence estimates
      - Returns rate estimates with the exception of population structure, which are in counts; convenient
   *  - Summary values
      - Can return mean, upper, and lower estimates using get_outputs
      - Returns draw-level estimates only
   *  - Age/sex/location specificity
      - Allows for specification across all these parameters, allows for grouping (via get_outputs) and/or aggregation (via make_custom_aggregates) across demographic categories
      - Returns *all* most-detailed age and sex estimates. Supports only one location at a time.
   *  - Format
      - Generally uses ID numbers that are not human-readable before pairing with get_ids information
      - Converts to human readable entity names rather than IDs and is compatible with formatting required for vivarium Artifacts and simulations

.. note::

   Generally, to convert between GBD shared function entity names (such as cause_name) to the entity name in Vivarium inputs, convert the GBD shared function entity name to all lower case and replace spaces with underscores. Python code to do this is shown below:

      :code:`vivarium_inputs_entity_name = gbd_entity_name.lower().replace(' ', '_')`

   There are some exceptions to this code that will require additional conversion, which can be viewed in the vivarium inputs source code found in the :code:`clean_entity_list` method, `found here <https://github.com/ihmeuw/gbd_mapping/blob/1511a4181d45ece5c146b6c5934e5d8b35774409/src/gbd_mapping_generator/util.py#L117>`_.