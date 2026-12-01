# Blood Cell Classifier · Math That Breaks Models

A real AI project, built old school: an 8-class classifier for microscope images of blood cells, written from the core math up, with no ready-made algorithms.

This is the code behind the video series **Math That Breaks Models** by Shriya Thakur. Each episode takes one piece of math, shows where it breaks on this real dataset, and fixes it. In the notebooks, every break stays visible: the broken line is commented out with what it produced (❌), and the fix runs right below it (✅).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shriya0001/math-that-breaks-models/blob/main/blood-cell-classifier/Code/Step1_BloodMNIST_preprocessing.ipynb)

![A few cells from each class](Results/Step1/bloodmnist_sample_grid.png)

---

## Results so far

| Step | Result |
|---|---|
| Cleaning | 17 images removed: exact duplicates, and images that also appear in the official test set |
| Split | 10,923 train / 2,731 validation (stratified 80:20) / 3,421 official test, untouched |
| Base-rate loss | **2.003** (cross-entropy of guessing from class frequencies; ln 8 = 2.079) |
| Naive Bayes on pixel histograms | **74.0%** validation accuracy (always guessing the most common class: 19.5%) |

The models in the coming steps have to start near a loss of 2.0 and beat 74%.

---

## Data

**BloodMNIST** (64 × 64) from MedMNIST: 17,092 RGB images of individual normal blood cells in 8 classes (basophil, eosinophil, erythroblast, immature granulocyte, lymphocyte, monocyte, neutrophil, platelet). It is not included in this repository.

1. Download **`bloodmnist_64.npz`** (156 MB) from the official Zenodo record: https://doi.org/10.5281/zenodo.10519652
   Direct file: https://zenodo.org/records/10519652/files/bloodmnist_64.npz?download=1
   MD5: `2b94928a2ae4916078ca51e05b6b800b`
2. Put it in a `Data/` folder inside your project folder on Google Drive.

**Dataset licence:** CC BY 4.0 (the code in this repository is MIT). **Please cite:**
- Yang J. et al. "MedMNIST v2: A large-scale lightweight benchmark for 2D and 3D biomedical image classification." *Scientific Data* 10, 41 (2023). https://doi.org/10.1038/s41597-022-01721-8
- Acevedo A., Merino A. et al. "A dataset of microscopic peripheral blood cell images for development of automatic recognition systems." *Data in Brief* 30, 105474 (2020). https://doi.org/10.1016/j.dib.2020.105474

Not for clinical use.

---

## Pipeline

Each notebook is one step and reads the files saved by the step before it.

| Step | Notebook | What it does | Math that breaks |
|---|---|---|---|
| 1 | `Code/Step1_BloodMNIST_preprocessing.ipynb` | Look at the data, check for blank and duplicate images, remove leakage, stratified 80:20 split, per-channel scaling, naive Bayes baseline, saves the cleaned images to `Processed_data/` | `uint8` wrap-around · product of probabilities underflows to 0.0 · `log(0)` = −inf |
| 2 | *coming* | Model training with stratified cross-validation | |
| 3 | *coming* | Inference | |

---

## How to run

The notebooks are written for **Google Colab** with the project folder on Google Drive.

1. Download the dataset (see above) into `Data/` in your Drive project folder.
2. Open a notebook in Colab. In its *Set Paths* cell, change `PROJECT_DIR` to your folder.
3. Run the steps in order. Outputs (figures, tables) go to `Results/`, and the cleaned data the next step needs goes to `Processed_data/` (Step 1 writes `bloodmnist_cleaned.npz`, about 210 MB, and `bloodmnist_preprocessing.json`).

Packages: see `requirements.txt`. Colab already has all of them.

---

## Books we follow (free online)

| Book | Chapters used so far |
|---|---|
| Goodfellow, Bengio, Courville. *Deep Learning.* MIT Press, 2016. https://www.deeplearningbook.org | Ch. 4.1 Overflow and Underflow · Ch. 5.5 Maximum Likelihood Estimation |
| Deisenroth, Faisal, Ong. *Mathematics for Machine Learning.* Cambridge University Press, 2020. https://mml-book.github.io | Later modules (linear algebra, probability, optimisation) |

University courses for each topic will be listed here once each link has been checked.
