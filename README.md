Land use and cover change accelerates cloud loss

The repository covers CESM2 data processing and analysis, statistical calculations, 
XGBoost–SHAP modeling, and figure generation. The processed model data associated with the main-text figures can be accessed through the repository links provided in the Data Availability section of the manuscript. 
Full CESM2 simulation outputs are not necessarily included in this repository.

Wherever possible, the original code retains detailed numerical output and figure display. 
Key statistics and intermediate diagnostic information are printed directly in the console or notebook output, while the corresponding figures are displayed upon execution. 
This allows users to compare the calculated results and visualizations directly with those reported in the manuscript, without relying solely on previously saved figures.

During the preparation and verification of the archived code and data, we observed that identical model hyperparameters and input data do not necessarily guarantee bit-for-bit identical numerical 
results across computational environments. Differences in Python and software package versions (particularly XGBoost and SHAP), 
model initialization, stochastic operations in machine learning, hardware, parallel computation, and floating-point precision may lead to numerical differences, 
including variations in model fitting metrics, SHAP values, and predictor importance rankings.
