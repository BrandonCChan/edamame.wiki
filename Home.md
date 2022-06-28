## **E**conomic **D**ecision **A**nalytic **MA**rkov **M**odel **E**valuation (EDAMAME)
Welcome to the edamame wiki!

## Repository overview
The structure of this repository can be broken down to 5 main directories: notebooks, examples, src, model_specifications, and model_outputs.

* **notebooks** - contains Jupyter notebooks that illustrate examples of how to use the API for conducting a CEA and running diagnostics on your model.
* **examples** - contains example scripts for those who do not like to use Jupyter.
* **src** - contains all the source code files that serve as the backbone for modeling and analysis.
* **model_specifications** - is the folder/directory with example excel docs for specifying a model.
* **model_outputs** - the default location hard-coded into the code to save model outputs to.

## Running a cost-effectiveness analysis
Would recommend creating a new Jupyter notebook in the notebooks directory or modifying the example notebook titled "Cost-Effectiveness Anlaysis.ipynb". The example notebook, "Cost-Effectiveness Anlaysis.ipynb", provides easy to follow example code and step-by-step process of using the developed code to conduct an analysis of two treatment arms. A basic overview would be described as follows:

1. Specify excel sheets for each arm being investigated (See model specification page for more details regarding how to do this)
1. i.e. one excel workbook per model arm. Everything for that model arm is isolated to it's own excel document. 
1. Use the run_model() function to return the model outputs for each arm
1. Follow the code in the example notebook to condense and transform results into usable form for analysis (ie. appropriate for plotting on CE plane or calculating ICER and 95%CIs) 
1. Use transformed results to calculate outputs of interest

If preferred, a plain python script version of this process is located in the repository in /examples/cost_effectivness_analysis.py