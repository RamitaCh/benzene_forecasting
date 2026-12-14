# A Comparative Study of Compressed LSTM, CNN1D-LSTM, and GRU Architectures for Sustainable Benzene Forecasting


## Required Dependencies
* pandas
* numpy
* seaborn
* matplotlib
* scikit-learn
* statsmodels
* tensorflow
* tensorflow-model-optimization
* shap
* lime
* jupyter


## Project Structure
```text
benzene_forecasting/
├── dataset/
│   └── AirQualityUCI.xlsx
├── 1_data_loading_and_preprocessing.ipynb
├── 2_data_exploratory_analysis.ipynb
├── 3_AI_modelling.ipynb
├── 4_assessment_and_evaluation.ipynb
├── 5_model_compression.ipynb
└── README.md
```
The notebooks are designed to be executed **in numerical order**:
   1. **`1_data_loading_and_preprocessing.ipynb`**
   2. **`2_data_exploratory_analysis.ipynb`**
   3. **`3_AI_modelling.ipynb`**
   4. **`4_assessment_and_evaluation.ipynb`**
   5. **`5_model_compression.ipynb`**


## References & Acknowledgments

### Dataset
* **Air Quality Dataset:** Vito, S. (2008). *Air Quality* [Dataset]. UCI Machine Learning Repository. https://doi.org (Licensed under CC BY 4.0; non-commercial research use only).
* **Introductory Paper:** De Vito, S., Massera, E., Piga, M., Martinotto, L., & Di Francia, G. (2008). *On field calibration of an electronic nose for benzene estimation in an urban pollution monitoring scenario*. Sensors and Actuators B: Chemical, 129(2), 750–757.

### Coursework Foundation
* **Academic Context:** Techniques and architectural patterns adapted from lab modules in **EEEM073: AI and Sustainability** at **University of Surrey** (Spring 2026), instructed by **Assoc. Prof. Erick Sperandio**.
* **Code Attribution:** Core pipeline and problem-specific implementation written independently; selected utility patterns adapted from course lab materials.