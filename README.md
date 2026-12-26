# Semi-Supervised Ultrasound Tumor Segmentation

Undergraduate thesis code for segmenting tumors in breast, ovarian and thyroid ultrasound images when only 20% of the training images have labels.

**Thesis title:** Frequency-Aware Semi-Supervised Tumor Segmentation Across Multi-Organ Ultrasound with Probabilistic Prototypes

**Students:** Tasnim Khan Tithi and Mariam Az Samia

**Supervisor:** Dr. Md Zahid Hasan, Professor

**Co-supervisor:** Md Aynul Hasan Nahid, Lecturer

Department of CSE, Daffodil International University, 2026.

## Method

FAMT-PPC is a Mean Teacher model that combines:

- a Haar wavelet front-end
- an Attention U-Net backbone
- a probabilistic prototype classifier that also uses high-frequency information

## Results

Pooled Dice on 1,176 test images, without test-time augmentation. Each result is from one training run.

| Notebook | Model | Labels | Test Dice |
|---|---|---|---|
| 01 | U-Net + PPC | 100% | 85.54% |
| 02 | U-Net + PPC | 20% | 78.12% |
| 03 | U-Net + wavelet + PPC | 20% | 83.88% |
| 04 | Attention U-Net + PPC | 20% | 80.23% |
| 05 | Wavelet + Attention U-Net + PPC | 20% | 81.25% |
| 06 | FAMT-PPC | 20% | 82.40% |

In these single runs, U-Net with the wavelet front-end (03) scored higher than FAMT-PPC (06).

## Limitations

- Notebook 03 is an extra run that is not part of the five configurations in the thesis report
- One run per model, so differences may be partly random
- The split is by image, not by patient
- No external test set
- This is research code and must not be used for medical decisions

## Data

5,889 images from three public datasets: BUSI_WHU (927), MMOTU (1,469) and TN3K (3,493). The images are not included. Please get them from their original sources and follow their terms.

## How to run

The notebooks were made for Kaggle with a GPU. Add the three datasets to the notebook, update the paths in Cell 1 and run the cells in order.

## References

- Yuan et al., probabilistic prototype classifier for semi-supervised segmentation, IEEE TMI, 2025
- Oktay et al., Attention U-Net, MIDL, 2018
- Tarvainen and Valpola, Mean Teacher, NeurIPS, 2017
- Yun et al., CutMix, ICCV, 2019
