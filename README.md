# Speech Emotion Recognition

An educational machine-learning project exploring supervised classification of labeled speech recordings using 1D and 2D convolutional neural networks.

## Dataset and methodology
The existing project uses CREMA-D recordings with six acted emotion labels. Audio preprocessing, feature extraction, augmentation, model training and evaluation are documented in the notebooks and report.

| Model | Input representation |
|---|---|
| 1D CNN | Zero-crossing rate, energy, RMS, chroma and MFCC features |
| 2D CNN | Mel spectrograms |

## Repository structure
- [1D CNN notebook](Codes/1D_CNN.ipynb)
- [2D CNN notebook](Codes/2D_CNN.ipynb)
- [Project report](Report03.pdf)

## Reproduce
Create an isolated Python environment and install Jupyter, TensorFlow, librosa, NumPy, pandas, matplotlib and scikit-learn. Obtain CREMA-D from its authorized dataset source (https://github.com/CheyneyComputerScience/CREMA-D), review dataset terms, configure notebook data paths, and run cells in order. Dependency versions and hardware requirements need to be pinned for exact reproducibility.

## Historical results
The previous README reported approximately 50–51% test accuracy for the 1D CNN and 57.09% for the 2D CNN. The 1D results were inconsistent between sections; consult the notebooks and project report before citing an exact figure. These results have not been independently rerun in this revision.

## Limitations
Acted emotion labels are not reliable indicators of a person's internal emotional state. This is a research and learning exercise, not a tool for clinical, employment or other consequential decisions. Evaluate speaker-disjoint splits, class imbalance and generalization before making broader claims.

## Roadmap
- Pin notebook dependencies and random seeds.
- Add reproducible preprocessing and speaker-disjoint evaluation.
- Document per-class precision, recall and confusion matrices.
- Compare a simple baseline with both CNN models.

## Team and archive provenance

The supplied project report credits Ammar Mohiuddin, Sai Varshith and Vyshnavi as team members. The December 2026 archive review verified that both CNN notebooks and the report match the recovered ZIP byte-for-byte. The notebooks are preserved as historical artifacts; individual contributions and upstream notebook attribution should be established before describing the work on a resume. No new model training or accuracy measurements were performed in this review. The report contains contact details; obtain team permission before further redistribution.
