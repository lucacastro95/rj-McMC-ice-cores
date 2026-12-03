# rj-McMC for inversion of ice core data 
Final code for 1-D rj-McMC inversion on dC/dt ice core time series. Below some useful information for your first run. 

# -- Requierements
The algorithm is written in Fortran77 and requires a gfortran compiler. Future algorithm versions including more recent code languages (e.g., Fortran90) will be added to this repository. 

# -- Code compilation
The code runs in the data folder. To compile the code:

1) Access the src folder;
2) compile the code through "./compile-all" (run "chmod +x compile-all" first, if compile-all is not an excetuble file)
3) Access the data folder;
4) run the code through "./run_job".


# -- Input files
Before the run, the algorithm checks for input files. These are:

- data.obs.001 (inverted quantity; i.e. dC/dt);
- temperature.dat (supporting dataset; i.e., T);
- prior.info (prior information on model parameters sampling range);
- rmcmc.in (chain info; i.e., n° of models, chains, and probability for a specific move to be chosen).


# -- Output files
The run produces several outputs which can be used to investigate the retrieved posterior distribution. These are:

- chain.log: provides information on each chain development along the run;
- samples.dat: provides information on location of Voronoi nuclei and associated model parameters value for each model; this is used to produce the a posterior distribution of model parameters which are later used to reconstruct the CO2 source and sink fluxes;
- mean_syn.001.dat: provides the comparison between reconstructed and observed quantity (i.e., dC/dt);
- syn.001.dat: provides syntehtic for the last model. This is used for synthetic tests.

# -- Creation of Source and Sink CO2 flux time histories
CO2 Source and Sink flux time histories are generated starting from samples.dat file. In postprocessing folder a python script in .ipynb is provided for the reconstruction.





