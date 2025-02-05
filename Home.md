Welcome to the transformer_EE wiki!

In this page you will find the following information for transformer_EE:

1. What is transformer_EE and what job does it do?
2. Understand the code structure of transformer_EE.

Note: this Wiki does not include the data extraction codes to get dataset for transformer_EE. However, the dataset formats required by transformer_EE will be discussed.

### What is transformer_EE?

Transformer_EE is a lightweight framework used to train transformer-encoder based models as neutrino energy estimators. An energy estimator, as it is called, predicts the energy of a neutrino based on the inputs. The inputs can be various variables such as the reconstructed energy of prongs in NOvA experiments. TransformerEE was developed as an alternative to the former [LSTM energy estimator](https://github.com/usert5432/lstm_ee). 

### What can transformer_EE do?

transformer_EE is primarily used to predict the energy of neutrinos and leptons (two target variables). By default, for muon neutrino charged current events, it predicts the energy of both the incoming neutrinos and the outgoing muons. For neutrino neutral current events, it predicts the energy of the incoming and outgoing neutrinos.
