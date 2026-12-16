# Math That Breaks Models

Code for the video series **Math That Breaks Models** by Shriya Thakur: the math behind machine learning, learned through real failures, on real biomedical data.

Every notebook keeps its breaks visible: the broken line is commented out with what it produced (❌), and the fix runs right below it (✅).

## Episodes

New episodes every Tuesday and Friday on [LinkedIn](https://www.linkedin.com/in/shriya-chandel-741855119/) and YouTube Shorts.

| Episode | What breaks, and the fix | Code |
|---|---|---|
| 0 | Trailer: what the series is, and the free syllabus it follows | |
| 1 | Softmax returns NaN: `exp()` overflows past about 709. Fix: subtract the biggest score first | |
| 2 | The loss becomes `inf`: a tiny probability underflows to 0.0 before the log. Fix: score − logsumexp(scores) | |
| 3 · Part 1 | The probability of 10,923 training labels underflows to 0.0. Fix: add logs instead of multiplying | [Step 1 notebook](blood-cell-classifier/Code/Step1_BloodMNIST_preprocessing.ipynb), "Break 2" |
| 3 · Part 2 | One single photo underflows too: the product of its 12,288 pixel probabilities hits 0.0 at pixel 238. Fix: the log gives −54,509 | [Step 1 notebook](blood-cell-classifier/Code/Step1_BloodMNIST_preprocessing.ipynb), "Break 3" |
| 4 | Ill-conditioning: changing one number by 0.001 moves the answer from (1, 1) to (0, 2). Fix: ridge, add 0.01 to the diagonal (weight decay) | `np.linalg.solve([[1, 1], [1, 1.001]], [2, 2.002])` |

## Projects

- [**Blood Cell Classifier**](blood-cell-classifier/): an 8-class classifier for microscope images of blood cells (BloodMNIST), built from the core math up.

## References

- Goodfellow, Bengio, Courville. *Deep Learning.* MIT Press, 2016. Free online: https://www.deeplearningbook.org (Ch. 4.1 [Overflow and Underflow](https://www.deeplearningbook.org/contents/numerical.html), Ch. 4.2 [Poor Conditioning](https://www.deeplearningbook.org/contents/numerical.html), Ch. 5.5 [Maximum Likelihood](https://www.deeplearningbook.org/contents/ml.html), Ch. 7.1 [Parameter Norm Penalties](https://www.deeplearningbook.org/contents/regularization.html))
- BloodMNIST, from MedMNIST v2 (CC BY 4.0): https://medmnist.com · data on Zenodo: https://doi.org/10.5281/zenodo.10519652

## Licence

Code: [MIT](LICENSE). The dataset is not included; it has its own licence (CC BY 4.0) and citations, listed in the project README.
