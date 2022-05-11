# BioLectorPy
- A small python package for plotting and analysing cultivation data from [m2p-labs' BioLector microbioreactors](https://www.m2p-labs.com/bioreactors/).

# Installation
It is recommended to install the package from the git repository:
`pip install git+https://github.com/sulheim/BioLectorPy.git`. 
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
```
fn =            "biolector_results.xlsx"
wellmap_fn =    "wellmap.csv"
fig_folder =    "results"
name =          "Test BioLectorPy"
delimiter =     ","

B = PlotResults(fn, wellmap_fn, fig_folder, name, delimiter = delimiter)
```

## Plot a specific parameter for all species (called strains here)
E.g. to plot the measured biomass (backscattering, a.u.) with gain 30 you type: 
```
B.plot_all_strains_growth(param = "Biomass - 30")
```
You will then get plots like the one below for each species (strain)
<a href="P. aeruginosa growth on different carbon sources"><img src="https://user-images.githubusercontent.com/3698562/167800653-ec0328bf-8fe5-4fc8-84df-a7a90a9c9bd4.png" align="left" height="500" ></a>




