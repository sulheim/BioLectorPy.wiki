# BioLectorPy
- A small python package for plotting and analysing cultivation data from [m2p-labs' BioLector microbioreactors](https://www.m2p-labs.com/bioreactors/).

# Installation
It is recommended to install the package from the git repository:

`pip install git+https://github.com/sulheim/BioLectorPy.git` 

One can also install the package from the PyPi repository, but this version can be somewhat outdated:
`pip install biolectorpy`

# Usage
## Make PlotResults instance
Import the class used to plot results from BioLector data into your python script:
`from BioLector import PlotResults`

You create an instance of the PlotResults class by specifying:
- path to your biolector data (spreadsheet)
- path to a wellmap describing the content of each well (csv-file)
- path to folder where figures should be stored
- delimiter of your csv file (i.e. ",", ";", or "\t")

The wellmap is a csv-file with the following columns:

Well |Strain |Medium | Replicate
-----|-------|-------|----------
A01  |E. coli|Glucose|1
A02  |E. coli|Mannose|1
A03  |E. coli|Alanine|1
...
F07  |P. aeruginosa|Alanine|2
F08  |P. aeruginosa|Malic acid|2

One can also optionally have a **Contamination** column with 1's indicating wells that are contaminated and therefore shoud be left out of the plots.

A minimal example looks like this:
```
fn =            "biolector_results.xlsx"
wellmap_fn =    "wellmap.csv"
fig_folder =    "results"
name =          "Test BioLectorPy"
delimiter =     ","

B = PlotResults(fn, wellmap_fn, fig_folder, name, delimiter = delimiter)
```
### Pro version
If your data comes from BioLectorPro you need to specify this when you create the instance, i.e.
`B = PlotResults(fn, wellmap_fn, fig_folder, name, delimiter = delimiter, pro_version=True)`

## Plot a specific parameter for all species (called strains here)
E.g. to plot the measured biomass (backscattering, a.u.) with gain 30 you type: 
```
B.plot_all_strains_growth(param = "Biomass - 30")
```
You will then get plots like the one below for each species (strain)
<a href="P. aeruginosa growth on different carbon sources"><img src="https://user-images.githubusercontent.com/3698562/167800653-ec0328bf-8fe5-4fc8-84df-a7a90a9c9bd4.png" align="left" height="500" ></a>




