# OptiMate3B

Source code for OptiMate3B and code to reproduce the results of [1].         
OptiMate3B is a three-body aware graph attention network for predicting the dielectric function of crystalline semiconductors and insulators.   
The purpose of this code package is mainly the reproduction of the results presented in Ref. [1].        
For direct usage, we suggest using the precompiled apps available at [2].        

**REQUIREMENTS**           
The version numbers are the versions that were tested - other versions might work, but success is not guaranteed.
- Python v3.12.2
    - Install the following packages (plus their dependencies) with miniconda/pip (see also requirements.txt):
        - pytorch v2.4.0 with CUDA v12.4 
        - pytorch_lightning v2.3.3
        - pytorch_geometric v2.5.3
        - ipykernel v6.29.3
        - ipython v8.24.0
        - pandas v2.2.2
        - pymatgen v2024.5.1
        - numpy v1.26.4

- Data and state_dicts, which are available at [3].

**USAGE**
1. Extract the data and graph files downloaded from [3] into the main folder.
2. Extract the state_dicts into the main folder
3. Run the OptiMate3B.ipynb notebook to recreate the results presented in Ref. [1]

**OPTIONAL**             
As indicated in the notebook, it is optional to recreate the graphs and/or train the models.      
If you want to retrain the models, simply run the respective cells.       
If you want to recreate the graphs, download the ab initio database from [4], extract them into folders named database and database_RPA, and then run the respective cells.

[1] Malte Grunert, Max Großmann, Erich Runge, Optical spectra prediction using three-body information, submitted
[2] Grunert, Malte; Großmann, Max; Runge, Erich (2026). OptiMate3B. figshare. Software. https://doi.org/10.6084/m9.figshare.30257629
[3] Grunert, Malte; Großmann, Max; Runge, Erich (2026). Data for evaluating OptiMate3B. figshare. Dataset. https://doi.org/10.6084/m9.figshare.30257551
[4] Grunert, Malte; Großmann, Max; Runge, Erich (2026). Dielectric Function of Semiconductors and Insulators under the Independent Particle Approximation and the Random Phase Approximation. figshare. Dataset. https://doi.org/10.6084/m9.figshare.30257689