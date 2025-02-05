Welcome to the transformer_EE wiki!

In this page you will find the following information for transformer_EE:

1. What is transformer_EE and what job does it do?
2. Understand the code structure of transformer_EE.

Note: this Wiki does not include the data extraction codes to get dataset for transformer_EE. However, the dataset formats required by transformer_EE will be discussed.

### What is transformer_EE?

Transformer_EE is a lightweight framework used to train transformer-encoder based models as neutrino energy estimators. An energy estimator predicts the energy of a neutrino based on the inputs. The inputs can be various variables such as the reconstructed energy of prongs in NOvA experiments. TransformerEE was developed as an alternative to the former [LSTM energy estimator](https://github.com/usert5432/lstm_ee). 

### What does transformer_EE do?

transformer_EE is primarily used to predict the energy of neutrinos and leptons (two target variables). By default, for muon neutrino charged current events, it predicts the energy of both the incoming neutrino and the outgoing muon. For neutrino neutral current events, it predicts the energy of the incoming and outgoing neutrinos.

### Code structure of transformer_EE

Under the transformer_EE directory, there are several scripts and a directory named transformer_ee.
* train_script.py: An example script to run a demo.
* batch_train_script.py: An example to run a number of trainings with different configurations.
* model_export.py: A script to export the trained model (best_model.zip, the best model saved by PyTorch during training) to a TorchScript file (*.pt) for deployment in other platform (e.g. C++)
* transformer_ee: source code directory of Transformer_EE package.

The transformer_ee directory contains a few subdirectories:
* **config**: stores the configuration files in JSON format read by the training scripts. After a JSON is loaded, it is converted to Python dictionary (train config) and user can make changes to it.
* **dataloader**: source code of dataloader used by transformer_EE. The acceptable formats of dataset files are CSV files or compressed CSV files (xz format). There are two dataframes available: 1. Pandas 2. Polars. Our performance benchmark shows that Polars uses much less memory, which allows us to use more workers (processes in PyTorch dataloader). Both the Pandas and Polars dataloader perform preprocessing of input data from CSV files, which includes computing means and standard deviations of inputs variables and applying normalizations using these statistics.
* **inference**:
  - _export.py_ contains functions that exports a trained model to TorchScript file.
  - _pred.py_ provides an example to perform predictions on any Pandas dataframe using a trained model.
  - _load_model_checkpoint.py_ provides a function to read a trained model and return a PyTorch model object.
* **logger**: definition of logger classes that track and record the status of training. Currently only WandBLogger (optional) is supported.
* **model**: definition of transformer_EE model. A transformer encoder is used to process sequential (vector) data (prongs in NOvA, tracks and/or showers in DUNE) and a multilayer perceptron is used to process scalar data (slice information in NOvA). Another multilayer perceptron combines the output from transformer encoder and former multilayer perceptron and generates the outputs.
* **train**:
  - _loss.py_: definition of different loss functions. Users can define their own base loss functions and assemble a linear combination of different base loss functions with coefficients in the JSON config file.
  - _loss_track.py_: a simple function to record the loss during training and make a plot of loss vs epoch. _optimizer.py_: different optimizers to use (configurable in JSON config file).
  - _train.py_: definition of a "trainer", the class that controls the details of training, including model training and evaluation. In the end of each epoch, if the average loss is lower than the previous epoch, a new model is saved as best_model.zip to _save_path_ defined in config file. After model training, the evaluation step will make predictions on the testset and save both predictions and targets in result.npz.
* **utils**:
  - _binstat.py_: make interesting plots to evaluate model performance. The functions in this files are designed for neutrino energy resolution plots and they are not automatically called during evaluation step of trainer.
  - _device.py_: provides functions to look up usable GPUs. Priority: NVIDIA GPU>Apple MPS>CPU. If users want to use AMD GPU or Intel GPU, they should modify this function.
  - _hash_json.py_: a function to calculate md5 hash of train config. Training results, including train configs, models, loss plots and predictions, will be saved in a folder named "model_HASH" under the _save_path_ directory.