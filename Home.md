The purpose is to highlight the main goals of the DEEPlasma project.

Ultimate Goal: Linear gyrokinetic pedestal mixing-length surrogate model (VTT) coupled with quasi-linear pedestal saturation rule (UAT) for accurate pedestal diffusivities. The diffusivities model can be coupled with a transport model (ASTRA or TORAX) for a pedestal evolution model that can be used to determine the transport limited pedestal height.

# Linear Gyrokinetic Mixing-Length Surrogate Model
The model needs to be data efficient and lightening fast. GENE is deterministic and we are taking it as a perfect ground-truth model with no errors or noise. This means that the model can safely overfit to the training data. The best model is one that goes straight through each data points and smoothly connects them. For this we can use GPR or a gaussian activated NN (could outperform GPR in higher than 12D and 10⁶ data point situations). To overfit with GPR we set the length-scale to be smaller than the closest distance between points and the noise to 0. To test the model we do not need a test set due to the overfitting criteria. We can simply check that it goes through each data point and that it is smooth between data points. Initially a test set can be used to check that this criteria is sufficient. 

Making a model that overfits is easy but selecting the training points data efficiently can be a challenge.

## Mixing-Length integral function is smooth
Although the mixing-length function suffers from discontinuities from mode transition it's integral function over ky likely does not. For the saturation rule we only need the mixing-length integral over ky to be accurate. So we can use Ionut Farcas's dimensionally adaptive sparse grids to select points in every dimension except ky.

When selecting the ky points for the integral we need to consider the discontinuities. I suggest an adaptive approach that stops when the integral converges. This will allow for less points when the function is smooth and more points when the function is complex and discontinuous.

## Dimensionality reduction, Auto-encoder, PCA
Once a set of independent parameters are selected and their ranges determined there will be locations of the parameter space that are physically impossible or physically irrelevant. Using experimental data one can see what parts of the space have been explored by modern tokamaks. By taking these points clouds and applying dimensionality reduction techniques one can arrive at a small set of dimensions to sample. This space can be filled with points and each point can be mapped to the origional space which should now only contain physically relevant points. This is especially useful for a sparse grid approach that does not take physical relevance into account otherwise. 

An alternative to this is active pool sampling. This is where the experimentally relevant points are apart of a pool of data points that could be sampled and labelled in batches. To ensure no neighbouring points are selected the points with the most model uncertainty are selected for the next batch.  




# Pages/Sections to Be Made in WIKI 
 - Input Parameter Space
 - Stability Classification (stable vs MTM vs MHD-like vs ETG vs ITG/TEM)
 - Efficient Sampling Methods
   - Dimensionality Reduction (PCA, Autoencoders)
   - Utilising Experimental Data for efficient sampling (steady state or elm crash and growth?)
      - Using Data as Training Points, (Ho et al: https://doi.org/10.1063/5.0038290)
      - Sampling from GPR, gaussian posterior of experimental profiles (Chilenski: https://doi.org/10.1088/0029-5515/55/2/023012)
      - Performing dimensionality reduction with experimental data points.
   - Sparse Grids, Adaptive Sparse Grids (Great if smooth)
      - Dimensionally adaptive sparse grids, uses intrinsic lower dimensionality (Ionut Farcas: https://doi.org/10.1016/j.jcp.2020.109394)
      - Spatially Adaptive Sparse Grids, helps break smoothness assumption
   - Active Learning (specific to each model)
 - Models
   - SVM Classifier and Regressor
   - XGBoost, Classifier and Regressor
   - MLP, Classifier and Regressor


## Neural Operator
GENE initial value solver evolves the distribution function in time and observes the instabilities as they grow to determine the instability characteristics (growth-rate, diffusivity etc). A neural operator would be trained to evolve the distribution function and this evolution would be passed to GENE to determine the instability characteristics. Ulises is working on Fourier neural operators for another model and might be able to work on something similar for GENE. GENE saves the distribution function and its resolutions within the checkpoint files. How easy it will be to interpret these files is another question. I need to check with Tobias about asking GENE to be able to take a series of distribution functions as input. If we can recreate the GENE checkpoint files I don't foresee this being much of an issue.

This would be able to provide all of GENE's outputs and not only the few that we have chosen to train regressors for. Is this highly sought after? 
 
# Pedestal Saturation Rule
It is not expected that fitting to linear runs will be sufficient and experimental data utilisation will be needed to fit a quasi-linear saturation rule that can capture the non-linear physics within the pedestal.

# Retired Ideas
## Classification and Regression strategy:
The hope was to use that the growthrate and mixing length is smooth within each instability and so by identifying the instability domain boundaries we can determine the smooth regions and only sample a few points per region. The final model would be a combination of a instability classifier and a regressor. 

This method does not seem viable because the mode transitions across the input space happen at a finer resolution than what is believed necessary for a quasi linear model and so collecting enough data to find the smoothness regions would require too much data and is likely overkill for the problem.
