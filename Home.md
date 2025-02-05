Welcome to the transformer_EE wiki!

In this page you will find the following information for transformer_EE:

1. What is transformer_EE and what job does it do?
2. Understand the code structure of transformer_EE.

Note: this Wiki does not include the data extraction codes to get dataset for transformer_EE. However, the dataset formats required by transformer_EE will be discussed.

### What is transformer_EE?

Transformer_EE is a lightweight framework used to train transformer-encoder based models as neutrino energy estimators. An energy estimator, as it is called, predicts the energy of a neutrino based on the inputs. The inputs can be various variables such as the reconstructed energy of prongs in NOvA experiments. TransformerEE was developed as an alternative to the former [LSTM energy estimator](https://github.com/usert5432/lstm_ee). 

### What can transformer_EE do?

transformer_EE is primarily used to predict the energy of neutrinos and leptons (two target variables). By default, for muon neutrino charged current events, it predicts the energy of both the incoming neutrinos and the outgoing muons. For neutrino neutral current events, it predicts the energy of the incoming and outgoing neutrinos.

### Code structure of transformer_EE

Under the transformer_EE directory, there are a few scripts and a directory named transformer_ee.
* train_script.py: An example script to run a demo.
* batch_train_script.py: An example to run a number of trainings with different configurations.
* model_export.py: A script to export the model to a TorchScript file for deployment in other platform (e.g. C++)
* transformer_ee: source code directory of Transformer_EE package.

The transformer_ee directory contains a few subdirectories:
* config: stores the configuration files in JSON format read by the training scripts.
* dataloader: source code of dataloader used by transformer_EE. The acceptable format of dataset files are CSV files or compressed CSV files(xz format). There are two dataframe available: 1. Pandas 2. Polars. Our performance benchmark shows that Polars uses much less memory, which allow us to use more workers (processes in PyTorch dataloader). Both the Pandas and Polars dataloader perform preprocessing of input data from CSV files, which includes computing means and standard deviations of inputs variables and applying normalizations using these statistics.
* inference: export.py contains functions that exports a trained model to TorchScript file. 