.. _costing_metaregression_vivarium_mncnh_portfolio:


..
  Section title decorators for this document:

  ==============
  Document Title
  ==============

  Section Level 1 (#.0)
  ---------------------

  Section Level 2 (#.#)
  +++++++++++++++++++++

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


MNCNH Portfolio Costing Meta-Regression
=======================================

.. sectnum::
  :depth: 3

.. contents::
  :local:
  :depth: 2

.. _costing_mr_overview:

Overview
--------

This document describes what happens to cost estimates after they have been
extracted from the literature: how they are standardized into comparable units,
how they are pooled into a single estimate per intervention, and how that estimate
becomes a cost that can be integrated into the
:ref:`MNCNH Portfolio simulation <2024_concept_model_vivarium_mncnh_portfolio>`.
The companion document,
:ref:`MNCNH Portfolio Costing Literature Review <costing_lit_review_vivarium_mncnh_portfolio>`,
covers the search strategy, the cost taxonomy, and the extraction sheet. We suggest you read 
that first if you have questions about the context of the input data used in the meta-regression
described here. 

.. _costing_mr_data_processing_sop:

How to process extracted unit costs
-----------------------------------

This section outlines the standard operating procedure (SOP) for processing our
cost data after it has been extracted from the literature. 
Please follow the steps below to ensure consistent and accurate processing of cost data.

**Step 1**
   Map the unit cost estimates reported in each included study to one or more
   cost categories in our
   :ref:`unit cost taxonomy (Wave 1) <costing_lit_review_unit_cost_taxonomy_wave1>`, and record the
   decision (see
   :ref:`Intervention-Specific Considerations <costing_mr_intervention_specific_considerations>`
   for where these decisions are documented).

**Step 2**
   Summarize the data sources for each cost category estimate (if reported by
   a given included study) in the Excel sheet linked `here <https://uwnetid.sharepoint.com/:x:/r/sites/ihme_simulation_science_team/_layouts/15/Doc.aspx?sourcedoc=%7B4FC73C66-8D1E-49CC-904B-8CC74C111EF1%7D&file=mncnh_costing_extraction_summary.xlsx&action=default&mobileredirect=true&share=cQpmPMdPHo3MSZBLjMdMER7xEgUDA-Jn1arthdXOR8lOElQFBg>`__.
   By doing this, we can track how specific values are informed in included
   studies (particularly for those studies that use modeled as opposed 
   to empirically observed costs) and ensure that we do not have duplicate 
   entries for the same cost category value (e.g., multiple included studies
   might independently report product cost from a single source such as the UNICEF
   Supply Catalog). This step is also important for tracking how each raw extracted
   estimate needs to be translated into a standardized format of cost per individual
   treated (more on this in the next step).

**Step 3**
   Manually process the input data for MR-BRT:

   i. Standardize each cost estimate to the cost of total treatment of one
      individual (e.g., product cost of 180 tablets of MMS for one pregnant
      person; personnel cost of providing a bottle of MMS tablets to one
      pregnant person). At a later stage, we will also standardize all
      estimates to USD 2026, but for now, make sure to include the currency
      (type and year) in which a given estimate is reported.

   ii. Each row in the input dataset corresponds to a single cost estimate. One
       study might have multiple cost category estimates reported (e.g., product cost of
       $X, personnel cost of $Y, and infrastructure cost of $Z). Some studies do
       not report total cost by category, but instead report a total cost and
       tell us which categories were included in that total (e.g., total
       treatment cost of $N, which includes product, personnel, and
       infrastructure costs). We are interested in using the most-detailed-as-possible
       data. If a study reports both cost category estimates and a total cost
       estimate, **only use the cost category estimates** so that we do not
       double-count.

   iii. Denote what each cost estimate (i.e., each row in the input dataset)
        includes using the ``{cost_category}_included`` columns: use ``1`` if
        that cost category is included in the estimate (i.e., in the number in
        the ``total_cost`` column) and ``0`` if it is not. For example, if a row
        pertains only to product cost, there should be a ``1`` in the
        ``product_cost_included`` column and ``0`` in all other cost category
        columns.

   iv. Some cost values are observed from a primary source (e.g., a randomized
       controlled trial might report that it paid $X in distribution costs for
       each person in the trial) and some values are modeled (e.g., the result
       of a regression analysis conducted by modelers). While we want to
       maximize the amount of primary, observed data in our meta-regressions,
       it is helpful to include modeled costs too, given limited data
       availability. We therefore include a ``modeled_vs_observed`` column in
       the input dataset. It has not yet been determined how we will use this
       column. With MMS, we tested several methods: model fit did not improve
       (and even worsened) when filtering to observed costs only, and using the
       column as a covariate was more promising, but for now we have decided not
       to pursue this further as a model design.

   v. Some studies include additional stratifications that may or may not be
      used as covariates in our meta-regression, but are helpful to extract to
      ensure the largest possible pool of input data. These might include:

      - **Location** (which we will likely use as a covariate in our models),
        e.g., a study that reports separate costs for three countries or
        regions.
      - **Year**, i.e., the year in which the cost data were collected or reported.
        Note: there are three types of 'year': the publication year (in the study ID),
        the year the cost data were collected (``data_year``), and the yearthe costs
        were reported (``currency_year``).
      - **Other stratifications**, e.g., a study that reports the unit costs of
        three different formulations of IV iron. Please include each of these
        estimates in their own row, but record the details in the ``addit_stratification``
        column. These other potential stratifications may include facility type (e.g., NGO-run vs.
        government-run) and rurality.

   vi. Once the data have been processed, save them as a CSV in
        ``R:\team\simulation_science\pub\models\vivarium_gates_mncnh\data\vivarium_gates_mncnh_costing\mrbrt``.
        This can be done from the command line (e.g., download and save the CSV
        to your homes directory on the cluster, then use ``mv`` to move it to
        the team drive). Follow the naming convention for each intervention
        CSV: ``mncnh_costing_extraction_{intervention}.csv``. 
        Please update the README file in the same directory accordingly.
        See ``R:\team\simulation_science\pub\models\vivarium_gates_mncnh\data\vivarium_gates_mncnh_costing\mrbrt\iron_int_costs.csv``
        as an example of the expected format for the processed CSV.

Meta-regression analysis with MR-BRT 
------------------------------------

Why MR-BRT?
+++++++++++

MR-BRT (Meta-Regression with Bayesian priors, Regularization, and Trimming) is a mixed-effects modeling tool 
developed by IHME that we are using to conduct our meta-regression analysis for each intervention in our portfolio.
It is typically used at IHME for calculating relative risks for the GBD, but we are applying it for use in a costing context.
It is well-suited for our input data, for which each intervention has a relatively small number of studies with one or
more rows of costs each, reporting different combinations of cost categories and other stratifications.
Through the inclusion of fixed effects and random effects in our models, MR-BRT can account for both between-study and 
within-study variation among input costs annd allow us to predict costs for each cost category with uncertainty.

We considered using ST-GPR (Spatio-Temporal Gaussian Process Regression; another modeling tool developed at IHME) for this analysis, 
but ultimately decided against it (for now) due to the relatively small number of studies available for each intervention.
If our input data allowed it, we might consider using ST-GPR in the future to better capture how costs vary over time.

Helpful resources
+++++++++++++++++

.. list-table:: Helpful resources for MR-BRT and meta-regression
  :header-rows: 1
  :widths: 30 70

  * - Resource
    - Description
  * - `MR-BRT documentation <https://mrtool.readthedocs.io/en/latest/index.html>`__
    - Documentation for ``mrtool``, the Python package that implements MR-BRT
  * - :ref:`Meta-analyses and meta-regressions on Vivarium Research <meta_analyses_and_meta_regressions>`
    - Vivarium Research page on meta-analyses and meta-regressions 
  * - `Health Metrics Toolbox <https://scicomp-docs.ihme.washington.edu/msca/book/current/01-introduction.html>`__
    - IHME learning resource on meta-regression and MR-BRT 

Using MR-BRT 
++++++++++++

Below are the steps we follow for our meta-regression analysis using MR-BRT: 

1. Standardize all rows in input data to USD 2026 using the IHME currency conversion script. The
   resulting dataset is saved as ``def_output_20260122 - VEN fix.dta`` in
   ``R:\team\simulation_science\pub\models\vivarium_gates_mncnh\data\vivarium_gates_mncnh_costing\mrbrt``.
   When we read in the input data, we inflate each row to 2026 values in the local currency using the IHME GDP deflator 
   and then convert to USD using the 2026 exchange rate.

2. Set up and run the simplest MR-BRT model possible: 

    .. math::

       c_{ij} = \sum_k \beta_k x_{ijk} + \epsilon_{ij}, \qquad \beta_k \geq 0

  where: 
  
  - :math:`c_{ij}` is the cost of row :math:`j` of study :math:`i` in 2026 USD.
  - :math:`x_{ijk}` is 1 if the row includes cost category :math:`k`, 0 if not. 
  - :math:`\beta_k` is then the cost of category :math:`k`, and the model cost of a row is the sum
    of the :math:`\beta_k` values for its included categories. 
  - :math:`\epsilon_{ij}` is the error term.
  - We constrain :math:`\beta_k` to be greater than 0 to ensure that all cost category values are non-negative.

  This simple version of the meta-regression has the following limitations: 

    - We do not account for uncertainty in the input data. Every row is treated as having a standard error of 1. 
      This means that all rows are weighted equally in the meta-regression, regardless of how confident we are in 
      the accuracy of each row's cost estimate. Additionally, we do not have a study-level effect, so we treat every 
      row as independent, even if multiple rows come from the same study; this means an included study with many input 
      rows will have more weight than studies with fewer rows.
    - We include both observed and modeled costs from the literature review, without filtering to observed costs only. 
      This may introduce bias if modeled costs systematically differ from observed costs or are based on assumptions as 
      opposed to empirical evidence.
    - We collapse the costs into 4 categories, instead of 6: administrative, training, and infrastructure costs are 
      combined into one 'admin' category. The other 3 categories are product, personnel, and distribution. 
    - We do not consider explanatory variables which may account for variation in costs across studies or rows, such as 
      location-specific socioeconomic factors like SDI or GDP per capita (which likely influence personnel costs), or 
      rurality (which may influence distribution costs).

3. Depending on what our input data allows, we may make the following changes (in the stated order) to the simple model 
described above: 

  - If there are sufficient observed costs such that each of the 4 categories (product, personnel, distribution, admin) 
    are represented by at least one row, we can filter the input data to observed only, removing modeled costs.
  - If there are sufficient observed costs such that each of the 3 admin categories are represented, we can un-collapse 
    these and calculate beta-coefficients for all 6 categories (product, personnel, distribution, admin, training, infrastructure).
  - After making the above adjustments, if there are more than 2 rows of different locations for personnel costs, we may
    include location-specific socioeconomic factors (e.g., SDI, GDP per capita) as covariates to account for variation in 
    personnel costs. Below is a description of how we could go about incorporating these covariates into the model:

     a. First, pull from GBD the explanatory variables of interest, such as SDI (GBD 2023 ID 881), GDP per capita
        (GBD 2023 ID 851), or median household consumption (GBD 2025 ID 2663). When pulling these from GBD, 
        use the ``location`` column from the cost data and map to a GBD location (i.e., either a country or group of countries,
        such as World Bank low income) and the ``data_year`` column to ensure the covariate corresponds to the year the cost 
        was observed.

     b. Next, merge the GBD data with the cost data, such that each row in our cost data has a column (e.g., ``sdi``) with the
        corresponding value from the GBD data.

     c. Finally, we can incorporate the covariate into our model. For example, if we are including SDI as a covariate for
        personnel costs, the model equation would be:

       .. math::

         c_{ij} = \sum_k \beta_k x_{ijk} + \gamma x_{ij,\text{personnel}} (\text{SDI}_{ij} - \text{SDI}_{\text{ref}}) + \epsilon_{ij}

      where: 

      - :math:`\gamma` is the coefficient for the SDI covariate and has no bound, so its effect can be either positive or negative
        (i.e., increase or decrease personnel cost).
      - :math:`\text{SDI}_{ij}` is the SDI value for row :math:`i` and cost category :math:`j`.
      - :math:`\text{SDI}_{\text{ref}}` is the reference SDI value. It could be calculated as the mean SDI value across all
        personnel rows in the dataset, or set to a specific value of interest, such as the SDI value for a particular location-year.

4. Once we have successfully run the MR-BRT model, there are a few different ways we can validate our results, outlined below:

    - *Model fit diagnostics*: We can examine our model fit by looking at residuals and RMSE values (a larger RMSE indicates poorer fit).
    - *Robustness checks*: We can assess the robustness of our model by performing sensitivity analyses, such as excluding certain studies
      and observing how these changes affect the model outputs. If we can predict a study's rows accurately using a model fitted without 
      that study, it indicates that our model has good predictive performance and is not overly reliant on any single study.
    - *External validation*: We can compare our model outputs to the raw input data as well as external data sources, such as costs
      estimated by other costing tools.


Outstanding questions
+++++++++++++++++++++

Below are some outstanding questions related to our current meta-regression analyses:

  - Are there additional covariates that should be included in the model? And if we add more covariates, 
    which covariates will be most relevant to which cost categories in which interventions? 
  - Should we pool data across interventions for certain cost categories? Which categories and which interventions?
    We have tested this out with IFA and MMS, because they are assumed to only differ in product cost. This may be more 
    difficult for other interventions such as IV iron, which has a relatively small amount of observed cost data 
    and is expected to differ greatly in multiple cost categories compared to other modeled interventions.
  - How can we account for uncertainty? (Note: this is two-fold: how to quantify our confidence in the costs
    reported by included studies, and how to propagate that uncertainty through our model outputs.)
  - How will our model process work with other types of interventions beyond IFA, MMS, and IV iron? 
  - How do our model outputs compare to modeled or observed costs reported in the literature or by other costing tools? 

.. _costing_mr_intervention_specific_considerations:

Intervention-specific considerations
------------------------------------

This section documents decisions and considerations made during the data processing and modeling of each intervention, 
including descriptions of the sources included as well as any concerns that arose specifically during the processing and modeling of that intervention.

.. todo:: 

  Add intervention- and study-specific notes for all interventions modeled so far (IFA, MMS, IV iron). 
  This will include things like how we mapped the cost categories reported in a given study to our taxonomy, 
  whether we consider a given estimate modeled or observed by the study authors,
  and other concerns that arose either during the processing or modeling stage. 

