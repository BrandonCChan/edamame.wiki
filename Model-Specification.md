



# Model Specification in Excel Workbooks

Specification of models are done in excel files (examples in ./model_specifications/): The excel workbook contains 4 sheets that define different components of the model: transitions, costs, utilities, and specification. The following sections outline the structure of each of these sheets.

Broadly speaking, the core of defining a model is done by specifying the "arrows" or transitions between states if you were to draw out a state transition diagram. These are defined in the transitions sheet of the templates or any existing models on the H drive. From there, corresponding costs and utilities need to be defined in the other excel sheets.

**Note:** Remember to specify terminal states as an A→ A transition with a constant (1.0) transition probability

**Why excel sheets?**

* You can easily stylize the excel document to keep track of model parameters easier (stay organized!)
* Most people know how to use excel, making collaboration easier. Also reduces the need for some annoyingly repetitive code for defining large models.
* Provides some form of preformatted documentation of model parameters to either reference or share 

## Transitions

**Important note on specifying parameters for time-dependent transitions using weibull or gompertz:**

* Parametrization of time-dependent transition probabilities are based on the STATA parameterization of weibull and gompertz (https://www.stata.com/manuals/ststreg.pdf) 

***

**Rows:**

* Each row represents a distinct transition between states in the described model the properties of the transition are denoted by the following columns

**Columns:**

* start_state :: the origin state (ie. the A in an A->B transition)
* end_state :: the destination state (ie. the B in an A->B transition)
* type :: specifies the 'type' of transition. Used by the code to handle the following parameter values when drawing a transition probability valid entries: time_dependent_weibull, time_dependent_gompertz, beta, gamma, residual, constant
* parameter_1 :: meaning depends on the specified type (described in table below)
* parameter_2 :: meaning depends on the specified type (described in table below)
* parameter_3 :: meaning depends on the specified type (described in table below)
* parameter_4 :: meaning depends on the specified type (described in table below)
* parameter_5 :: meaning depends on the specified type (described in table below)
* parameter_6 :: meaning depends on the specified type (described in table below)
* parameter_7 :: meaning depends on the specified type (described in table below)
* notes :: space for additional descriptions you may want to add. Does not contribute or influence model at runtime.

### Available transition types

Table denoting available transition types and what each parameter correlates to. Empty parameter fields denote an unused field that is unused for any given transition type.

<html>
<body>
<!--StartFragment-->

Transition Type | Description | parameter_1 | parameter_2 | parameter_3 | parameter_4 | parameter_5 | parameter_6 | parameter_7
-- | -- | -- | -- | -- | -- | -- | -- | --
constant | Define a "static" transition probability that does no vary between iterations or cycles . | A float between 0 and 1 (inclusive) |   |   |   |   |   |  
residual | The "leftover" or "remainder" of the population in a state after other transition probabilities are calculated and summed. |   |   |   |   |   |   |  
beta | Define a transition probability as a number between 0 and 1 characterized as a beta distribution with the form beta(a, b-a) as per the green book by Briggs et al. | "Numerator" A. i.e. number of observed events of interest | "Denominator" B. i.e. total number of observations |   |   |   |   |  
beta_r2p | Characterization/conversion of a transition probability as a rate over time. Based on an initial representation of a beta distribution observed over a period of time. | "Numerator" i.e. number of observed events of interest | "Denominator" i.e. total number of observations | Time period in years that the events were observed over |   |   |   |  
gamma | Not sure if you'd ever use (especially since a gamma isn't bound by 0-1), but it is an option to use | Mean | Variance |   |   |   |   |  
time_dependent_weibull | Defining a transition probability that varies between cycles based on the difference in value of a survival function between two points of time. | 'const' | 'p' (rho) |   |   |   |   | unit of time (day, month, year) that the underlying data the weibull was fitted to was in
time_dependent_weibull_RR | Same as above, but with a rate reduction applied to the underlying weibull based on a log hazard ratio. | 'const' | 'p' (rho) |   |   | log(HR) | standard deviation of log(HR) | unit of time (day, month, year) that the underlying data the weibull was fitted to was in
probabilistic_time_dependent_weibull | Defining a transition probability that varies between cycles based on the difference in value of a survival function between two points of time - but with variability based on the sampling of the constant and rho. Typically rho (p) has a defined SE of zero and the variability is only introduced by the SE in the regression constant. See prior DLBCL paper (Ian) appendix for details of this method. | 'const' | 'p' (rho) | standard error of 'const' | standard error of 'p' |   |   | unit of time (day, month, year) that the underlying data the weibull was fitted to was in
probabilistic_time_dependent_weibull_RR | Same as above, but with a rate reduction applied to the underlying weibull based on a log hazard ratio. | 'const' | 'p' (rho) | standard error of 'const' | standard error of 'p' | log(HR) | standard deviation of log(HR) | unit of time (day, month, year) that the underlying data the weibull was fitted to was in
time_dependent_gompertz | Defining a transition probability that varies between cycles based on the difference in value of a survival function between two points of time | 'const' | 'p' (rho) |   |   |   |   | unit of time (day, month, year) that the underlying data the gompertz was fitted to was in
probabilistic_time_dependent_gompertz | Defining a transition probability that varies between cycles based on the difference in value of a survival function between two points of time - but with variability based on the sampling of the constant and rho. Typically rho (p) has a defined SE of zero and the variability is only introduced by the SE in the regression constant. See prior DLBCL paper (Ian) appendix for details of this method.Note: unsure if method extends to a gompertz in the same way as a weibull | 'const' | 'p' (rho) | standard error of 'const' | standard error of 'p' |   |   | unit of time (day, month, year) that the underlying data the gompertz was fitted to was in

<!--EndFragment-->
</body>
</html>

## Costs

**Rows:**

* Each row represents the cost associated with each state

**Columns:**

* state :: name of the state with associated cost
* type :: method to apply costs. Options include 'static', 'beta' and 'gamma'. beta and gamma utilize the variance and cost (mean) to sample a cost for a given state and iteration
* cost :: cost of being in the corresponding state (assumes pre-adjusted to some year)
* cost_variance :: variance of the cost (as the actual variance, not a percentage)
* notes :: space for additional descriptions you may want to add. Does not contribute or influence model at runtime.

## Utilities

**Rows:**

* Each row represents the utility associated with each state

**Columns:**

* state :: name of the state with associated cost
* type :: method to apply utilities. Options include 'static', 'beta' and 'gamma'. beta and gamma utilize the variance and cost (mean) to sample a utility for a given state and iteration
* utility :: cost of being in the corresponding state (assume pre-adjusted to some year)
* utility_variance :: variance of the cost (as the actual variance, not a percentage)
* notes :: space for additional descriptions you may want to add. Does not contribute or influence model at runtime.

## Specification

**Rows:**

* max_iterations :: number of iterations to run
* time_horizon :: maximum amount of time to model (in years)
* cycle_length :: "step size"/length of time of each cycle (days)
* discount_rate :: discount rate to be applied to costs and utilities
* name_start_state :: which state to initialize the population in (ie. allocate all to initial state)