# Neural Networks and Deep Learning Experiments

A collection of neural-network and deep-learning experiment scripts,
accompanied by a guide document and a small set of shared Python
dependencies.

The repository currently contains experiments covering convolutional
networks, recurrent networks, sequence labelling, neural machine
translation, energy-based models, and generative models.

## Included experiments

  -------------------------------------------------------------------------
  Script                                    Experiment
  ----------------------------------------- -------------------------------
  `Experiment_8_LeNet_MNIST.py`             LeNet on MNIST

  `Experiment_9_ResNet50_CIFAR10.py`        ResNet50 on CIFAR-10

  `Experiment_10_VGG16_CIFAR10.py`          VGG16 on CIFAR-10

  `Experiment_11_Character_Level_LSTM.py`   Character-level LSTM

  `Experiment_12_NER_BiLSTM.py`             Named-entity recognition with
                                            BiLSTM

  `Experiment_13_NMT_Attention.py`          Neural machine translation with
                                            attention

  `Experiment_14_RBM_SVM.py`                Restricted Boltzmann machine
                                            and SVM

  `Experiment_15_DCGAN_MNIST.py`            DCGAN on MNIST
  -------------------------------------------------------------------------

## Requirements

The checked-in `requirements.txt` lists:

-   TensorFlow
-   scikit-learn
-   Matplotlib
-   NumPy

Install the dependencies:

``` bash
pip install -r requirements.txt
```

## Running an experiment

Run the required script from the repository root. For example:

``` bash
python Experiment_8_LeNet_MNIST.py
```

The scripts are independent experiments; each may have its own dataset,
runtime, and hardware requirements.

## Reference material

`NNDL_Experiments_8-15_Guide.pdf` accompanies the experiment scripts.

This repository is an experiment collection, not a single packaged
application or a benchmark suite.
