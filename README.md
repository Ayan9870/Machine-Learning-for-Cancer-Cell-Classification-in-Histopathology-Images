# Machine Learning for Cancer Cell Classification in Histopathology Images

---

## Project Overview

This notebook presents a comprehensive machine learning solution for **Classifying Images of Colon Cancer**. The project involves developing an end-to-end system to classify histopathology images of colon cells, addressing both binary cancer detection and multi-class cell type classification using 27x27 RGB images from 99 patients.

---

## Access to Code 🔒

The source code for this project is **private** and available upon request.  

If you're an **employer** or **recruiter** and would like to review the code, please **request access via email** at **ayanhashmi205@yahoo.com**.

---

## Installation 📦

#### Clone this repo

```bash
git clone https://github.com/ayanhashmi/machine-learning-for-cancer-cell-classification-in-histopathology-images.git
cd colon-cancer-classifier
```

#### Launch notebook

```bash
jupyter notebook cancer_cell_classification.ipynb
```

---

## Features 📋

* Binary classification: Identify whether a cell is cancerous (`isCancerous`)
* Multi-class classification: Detect cell types (epithelial, fibroblast, inflammatory, others)
* Complete ML pipeline: preprocessing, model training, and evaluation
* Visualizations: confusion matrices, sample predictions, evaluation plots
* CNN model trained from scratch (no transfer learning)
* Results evaluated against metrics reported in academic research

---

## Algorithm 🔍

### Supervised Machine Learning – Binary & Multi-class Modules

#### Binary Classifier: `isCancerous`

* Custom CNN model – highest F1-score for binary classification  
* Compared with traditional models for baseline reference

#### Multi-class Classifier: `cell-type`

* Custom CNN model – highest performance in classifying cell types  
* Compared with traditional models for baseline reference

---

## Independent Evaluation 🧪

Results were reviewed against published findings from many different papers. Overall, the performance was qualitatively and quantitatively compared to results in the literature for Independent Evaluation.

---

## Results Summary 📊

| Module       | Best Model     | Accuracy     | Notes                          |
|--------------|----------------|--------------|--------------------------------|
| isCancerous  | CNN		     | ~92% F1      | Best overall for binary label   |
| cell-type    | CNN            | ~84% Accuracy| Best generalisation in multi-class label |

---

## Author ✨

| <a href="https://github.com/ayan9870" target="_blank">**Muhammad Ayan Hashmi**</a> |
|:--:|
| ![Ayan Hashmi](https://github.com/ayan9870.png?size=100) |
| [`github.com/ayan9870`](https://github.com/ayan9870) |

---

## License
[![License](http://img.shields.io/:license-mit-blue.svg?style=flat-square)](http://badges.mit-license.org)

- **[MIT license](http://opensource.org/licenses/mit-license.php)**
