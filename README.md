# Deep Learning Training Improvements (Course Project)

This repository contains a deep learning course project focused on **analyzing an existing baseline training pipeline and improving it** through training loop modifications, regularization, and data augmentation.

The emphasis of this work is on:
- understanding baseline deep learning code
- modifying key functions
- improving training stability and model generalization
- documenting changes and evaluation clearly

---

## Project Background (Important)
This project was completed as part of a deep learning course assignment.

The assignment required starting from an existing deep learning implementation (baseline) and focusing on **observing the code, identifying weaknesses, and applying improvements**.

Due to the age of the project, the exact original baseline reference is no longer available.  
However, the improvements, experiments, and evaluation presented in this repository reflect my own work and understanding.

---

## My Contributions / Improvements
The following improvements were implemented and evaluated in the notebook:

- **Training loop improvements** (refactoring and modifying training flow for better stability and tracking)
- **L2 regularization** via optimizer `weight_decay`
- **Data augmentation improvements** through modifications to the data loader
- **Improved evaluation and logging** to better monitor training behavior and outputs

You can find the key improvement section under the notebook heading:
> **Evaluation** — where baseline functions are modified to apply improvements.

---

## Files
- `improved_training_notebook.ipynb` — main notebook containing the improved training pipeline
- `images/` — optional screenshots (loss curves, sample outputs)

---

## How to Run
### 1) Install dependencies
```bash
pip install -r requirements.txt
