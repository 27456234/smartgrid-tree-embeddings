# Decision Tree Embeddings with Autoencoders for Smart Grid Fault Diagnosis

Code used in the MEng (Structured) Industrial Engineering research assignment of M. Phosa, Stellenbosch University, 2026.

## Files

* `Data_for_UCI_named.csv`: Electrical Grid Stability Simulated Data set (Arzamasov, Böhm & Jochem, 2018).
* `ExperimentA_OriginalPipeline.ipynb`: Experiment A (original pipeline) and the diagnostic controls. Its Section 8 is an earlier version of Experiment B, replaced by the Experiment B notebook. (Originally named SmartGrid_TreeEmbedding_AE.ipynb.)
* `ExperimentB_CorrectedPipeline.ipynb`: Experiment B (corrected design, five-fold cross-validation, reference models, statistical tests, sensitivity, noise and timing analyses), which produced the Experiment B results reported. (Originally named SmartGrid_TreeEmbedding_AE_v2.ipynb.)
* `ExperimentC_RuleClustering.ipynb`: Experiment C (k-means clustering of the encoded decision rules). (Originally named SmartGrid_RuleClustering_v3.ipynb.)

## Environment

Run on a Google Colab CPU runtime with Python 3.13, scikit-learn 1.6.1, TensorFlow 2.21.0 and XGBoost 3.4.1. Place the CSV in `MyDrive/Research/Data/`.

## Expected runtime

About 10 minutes for Experiment A (the complete notebook takes longer because it also runs the earlier version of Experiment B), 1.5–2.5 hours for Experiment B and 15–20 minutes for Experiment C.
