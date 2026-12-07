<p align="center"><img src=".github/banner.svg" alt="SmaranAI. Alzheimer's stage detection from brain MRI." width="100%"/></p>

<p align="center">
  <img src="https://img.shields.io/badge/NUS_School_of_Computing-June_2025-7c8cff?style=for-the-badge" alt="NUS School of Computing, June 2025"/>
  <img src="https://img.shields.io/badge/Grade-Distinction-0b2147?style=for-the-badge" alt="Distinction"/>
  <img src="https://img.shields.io/badge/Project_of_the_batch-SmaranAI-3aa0ff?style=for-the-badge" alt="Project of the batch"/>
</p>

# SmaranAI

A deep learning model that reads brain MRI scans and detects Alzheimer's disease and its stage. Built by Team 3, Crawl and Conquer, in the Applied Machine Learning with Generative AI programme at the National University of Singapore, School of Computing. It was awarded project of the batch.

## The problem

Alzheimer's often goes undetected until it is late. Standard diagnosis is slow and can rely on expensive or invasive tests such as PET scans and lumbar punctures. A model that reads a routine MRI and flags both the disease and its stage can support earlier, better informed care.

## The data

- **85,000+ brain MRI slices** from the OASIS dataset ([Kaggle](https://www.kaggle.com/datasets/ninadaithal/imagesoasis)).
- **4 classes:** Non Demented, Very Mild Dementia, Mild Dementia, Moderate Dementia.
- **The hard part:** the data is heavily imbalanced. Non Demented is about 77% of the images and Moderate Dementia about 0.5%. We used targeted data augmentation on the small classes so the model would not simply learn to say "healthy".

## How it works

```
MRI slice ──► Stage 1: Demented or not? ──► Stage 2: which stage?
              Inception ResNet V2              CNN classifier
```

| Stage | Model | Job |
|---|---|---|
| 1 | Inception ResNet V2 | Binary: Demented or Non Demented |
| 2 | CNN with convolution blocks, batch normalisation and dropout | Very Mild, Mild or Moderate |

**Stage 1 results** on a held out test set of 7,200 scans:

| Class | Precision | Recall | F1 |
|---|---|---|---|
| Non Demented | 0.93 | 0.97 | 0.95 |
| Demented | 0.97 | 0.93 | 0.95 |
| **Accuracy** | | | **0.95** |

## What is in this repo

| File | What it is |
|---|---|
| `Final2 (1).ipynb` | Training notebook: preprocessing, augmentation, models, evaluation |
| `prediction_file.ipynb` | Runs the trained model on new scans |
| `interface.html` | A simple demo interface |
| `Team_3_Crawl_and_Conquer.pdf` | The final presentation |
| `dataset_link.txt` | Where the data comes from |

## Lessons

- Imbalance matters more than architecture. Accuracy looks great on a dataset that is 77% one class; per class recall tells the truth.
- Deep residual networks need real GPU memory. Training on laptops meant long runs and careful batch sizes.

## Team

Shruthi Reddy, J B Santosh Shivam, Sushyanth Mohan, Aswin Kumar and [Tarun Shukla](https://tarunshukla.com). Mentored by Naman Kamra. Faculty in charge: Amir Hussain.

> A research project for learning. It is not a medical device and must not be used for diagnosis.
