# Math That Breaks Models

Code for the video series **Math That Breaks Models** by Shriya Thakur: the math behind machine learning, learned through real failures, on real biomedical data.

Every notebook keeps its breaks visible: the broken line is commented out with what it produced (❌), and the fix runs right below it (✅).

## Episodes

| Episode | Topic | Code |
|---|---|---|
| 3 · Part 1 | Multiplying probabilities underflows to 0.0; add logs instead | [Step 1 notebook](blood-cell-classifier/Code/Step1_BloodMNIST_preprocessing.ipynb), "Break 2" |

## Projects

- [**Blood Cell Classifier**](blood-cell-classifier/): an 8-class classifier for microscope images of blood cells (BloodMNIST), built from the core math up.

## References

- Goodfellow, Bengio, Courville. *Deep Learning.* MIT Press, 2016. Free online: https://www.deeplearningbook.org (Ch. 4.1 [Overflow and Underflow](https://www.deeplearningbook.org/contents/numerical.html), Ch. 5.5 [Maximum Likelihood](https://www.deeplearningbook.org/contents/ml.html))
- BloodMNIST, from MedMNIST v2 (CC BY 4.0): https://medmnist.com · data on Zenodo: https://doi.org/10.5281/zenodo.10519652

## Licence

Code: [MIT](LICENSE). The dataset is not included; it has its own licence (CC BY 4.0) and citations, listed in the project README.
