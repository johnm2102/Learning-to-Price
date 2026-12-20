# Learning to Price: Machine Learning Surrogates for Stochastic Financial Models


Code, Jupyter Notebooks and experimental outputs for training, evaluating machine learning surrogate models. 


## Repo Structure
```text
src/
|-- README.md
\-- heston/
    |-- reference_validation.ipynb                              # Section 6: Reference Pricer convergence
    |-- exp_baseline.ipynb                                      # Section 7.1   
    |-- exp_trainingsize.ipynb                                  # Section 7.2
    |-- exp_architecture.ipynb                                  # Section 7.3
    |-- exp_model_comp.ipynb                                    # Section 7.4
    |-- exp_robustness.ipynb                                    # Section 7.5 
    |-- exp_comp_eff.ipynb                                      # Section 7.6
    |-- exp_input_output.ipynb                                  # Section 7.7
    |
    |-- reference_validation                                    # Outputs from reference_validation.ipynb 
    |-- experiment_baseline                                     # Outputs from exp_baseline.ipynb   
    |-- experiment_training_size_results                        # Outputs from exp_trainingsize.ipynb 
    |-- experiment_architecture_results                         # Outputs from exp_architecture.ipynb   
    |-- experiment_model_comparison_results                     # Outputs from exp_model_comp.ipynb 
    |-- experiment_robustness                                   # Outputs from exp_robustness.ipynb
    |-- experiment_computational_effiency_result                # Outputs from exp_comp_eff.ipynb
    |-- experiment_scaling                                      # Outputs from exp_input_output.ipynb
```


## Requirements 
- a line of code is available on every notebook, and simply needs to be uncommented for the installation to run:
    - Python 3.8+
    - QuantLib (tested with 1.43)
    - numpy
    - pandas
    - scipy
    - sckit-learn
    - matplotlib
    - xgboost
    - joblib 
