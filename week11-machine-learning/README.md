# CICF Week 11

This week, we will look at some data wrangling on a tabular dataset.
We will then fit a decision tree and a random forest models to the data.

## Tutorial

This class focuses more on the tools and concepts you might encounter related to cyberinfrastructure.
This means we are not going to cover the mathematics behind the machine learning algorithms in much depth.
However, I encourage you to look at these materials if you find the techniques interesting.
This tutorial and the next are based on the Practical Deep Learning for Coders lessons by Jeremy Howard.
References are included in the [Resources](#Resources) section at the end of this file.

### Decision Trees and Random Forests

Before running the notebooks on NDP, make sure you have clicked **Install requirements.txt** in the NDP Widget for your current session (see [Getting Started](../getting-started/README.md)).

Open [random-forest.ipynb](random-forest.ipynb) in JupyterLab (select a Python kernel if prompted) and work through the tutorial on decision trees and random forests using ocean profiler data from the Ocean Observatories Initiative (OOI).

The tutorial uses the bundled [`ooi_pioneer_profiler.csv`](ooi_pioneer_profiler.csv) file, so it does not require credentials or an external download during class. The file is a curated teaching subset of OOI Coastal Pioneer profiler observations from 2019. Its source dataset is the OOI ERDDAP Coastal Pioneer profiler collection; the local CSV preserves the sensor values needed by the notebook and adds the teaching labels `mooring` and `season`.

The classification target is `high_chlorophyll`, defined in the notebook as `chlorophyll_a > 0.5` ug/L. This is a teaching label, not a universal ecological threshold. The notebook uses a random row split to keep the decision-tree lesson simple; because profiler observations are time series, the resulting validation score should be treated as instructional rather than as a time-independent scientific estimate.

OOI data should be acknowledged as described in the [OOI acknowledgment guidance](https://oceanobservatories.org/how-to-use-acknowledge-and-cite-data/). The underlying profiler data can be explored through the [OOI ERDDAP data-access form](https://erddap.dataexplorer.oceanobservatories.org/erddap/tabledap/ooi-cp04ospm-wfp01-03-ctdpfk000.html).

### tar.gz

A file format you will probably see are `.tar.gz` files.
This file is actually two pieces: a "tar" file, which groups many files together, just like a primitive ZIP file;
and the whole thing is compressed using the GZIP compression algorithm.
You can work with them with the `tar` command:

To untar everything into the current directory:

    tar xvfz my-file.tar.gz

To list the files in the tar file

    tar tvfz my-file.tar.gz

(Why are they a primitive form of a ZIP file? Because a zip file has a _central directory_ at the end which
is an index to all the files stored inside it.
Tar files do not have that; they are just a long sequence and there is no way to extract an individual file
without starting at the beginning.)

### Random Forests and NEON Data

The required Python packages (`scikit-learn`, `seaborn`, `xgboost`, `boto3`, and `python-dotenv`) are included in the repository's `requirements.txt` (installed via the NDP Widget).

We are going to work with mosquito data collected by the National Ecological Observatory Network (NEON).
The data is hosted on the CICF cloud storage in Digital Ocean.

You will:
1. Download the dataset using `boto3`.
2. Clean and preprocess the data.
3. Train a Random Forest model to predict mosquito counts.
4. Train and evaluate an XGBoost model.
5. Compare the models, interpret feature importance, and write a short reflection describing your choices, results, limitations, and one proposed improvement.

The activity is in the notebook [mosquito-random-forest.ipynb](mosquito-random-forest.ipynb).

## Resources

Sources for this tutorial:

- [Random Forests - Practical Deep Learning for Coders](https://course.fast.ai/Lessons/lesson6.html)
- ["How Random Forests Really Work"](https://www.kaggle.com/code/jhoward/how-random-forests-really-work/).
- [Neural Net Foundations](https://course.fast.ai/Lessons/lesson3.html)

Other interesting links:

- [Google Colab](https://colab.research.google.com/) provides a Jupyter notebook-like interface on top of a cloud computing platform. Definitely worth looking at.
- [OOI Data Explorer](https://dataexplorer.oceanobservatories.org/) and [OOI ERDDAP](https://erddap.dataexplorer.oceanobservatories.org/erddap/index.html) provide access to the Ocean Observatories Initiative profiler datasets used in `random-forest.ipynb`.
- [Astronomers Dig Up the Stars That Birthed the Milky Way](https://www.quantamagazine.org/with-ai-astronomers-dig-up-the-stars-that-birthed-the-milky-way-20230328/)
- [Cornell Machine Learning Course](https://www.cs.cornell.edu/courses/cs4780/2015fa/page4/)
- [Google Machine Learning Course](https://developers.google.com/machine-learning/crash-course/ml-intro)
- [Library of Statistical Techniques](https://lost-stats.github.io/)
- [Bias-Variance Tradeoff](https://en.wikipedia.org/wiki/Bias%E2%80%93variance_tradeoff)
- [UC Irvine Machine Learning Repository](https://archive-beta.ics.uci.edu/) has a bunch of datasets.
