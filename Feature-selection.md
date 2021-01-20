# <span style="color:blue"></span>
<p align="center">
  <img src="https://github.com/smlacava/Metis/blob/main/Images/owl_logo.png" width="200" title="hover text">
</p>

#

The **feature selection** allows to execute either a *feature selection* or a *feature extraction* from the analyzed dataset.

<br><br>

#

<br><br>

The **feature selection** (or variable selection) allows to select a subset from all the features present in a dataset (for example, in the data matrix).

The feature selection is used for one (or more than one) of the following reasons:
- Test the single groups of variables during the analysis
- Speedup the training of machine learning models
- [Simplify the models](https://statlearning.com/ISLR%20Seventh%20Printing.pdf), allowing an easier interpretation
- [Reduce overfitting](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4437376/)
- [Remove redundant or irrelevant features without (or slightly) loosing information](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4437376/)

<br>

Currently, the only implemented feature selection algorithm is the column selection.

<br><br>

#

<br><br>

Unlike the feature selection, the *feature extraction* transforms the initial set of features into a new one, in which the derived features are informative and non-redundant.

The reasons which leads to the execution of a feature extraction algorithm are the more or less the same considered for the feature selection.

However, in general feature selection is used for selecting the most useful features (for example, for training a machine learning model) among existing features, while feature extraction aims at providing more "useful" ones.

<br>

Currently, the feature extraction algorithm which are available in the toolbox are:

- Principal Component Analysis
- Independent Component Analysis

<br><br>

# 

<br><br>

Metis allows to choose the number of features which have to be selected (or extracted), or their index in the column selection case, and then the algorithm to use.

In the following section, there is a brief explaination of each one.

<br><br>

# Column selection

The *column selection* algorithm allows to simply select the wished features by specifying the related index.

It has to be taken into account that the number of the first feature is considered to be 0 (so, considering N features, the last one will be N-1).

<br><br>

# Principal Component Analysis

# Independent Component Analysis