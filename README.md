Speech Emotion Recognition (SER)
Overview
The Speech Emotion Recognition (SER) project leverages deep learning techniques to classify audio speech signals into various emotional categories, such as happy, sad, anger, fear, disgust, and neutral. By utilizing both 1D and 2D Convolutional Neural Networks (CNNs), the system demonstrates the application of machine learning in understanding human emotions through audio data. This project employs the Crema dataset as the primary data source and includes preprocessing, feature extraction, model training, and evaluation.


Dataset
This project utilizes the Crema dataset, which contains labeled audio samples representing six emotions:

Happy
Sad
Anger
Fear
Disgust
Neutral
The dataset is preprocessed to split it into training, validation, and test sets, with:

70% of data allocated for training and validation for 2D CNN.
80% of data allocated for training and validation for 1D CNN.
Provisions for cross-validation are implemented for enhanced model reliability.
Features Extracted
The project utilizes advanced feature extraction techniques tailored to the specific needs of each model:

1D CNN Features:
Zero Crossing Rate
Energy
Root Mean Square (RMS)
Chroma Short-Time Fourier Transform
Mel-Frequency Cepstral Coefficients (MFCCs)
2D CNN Features:
Mel Spectrograms (with data augmentation techniques such as frequency masking)
How to Run the Project
Step 1: Set Up the Environment
Create a virtual environment and install dependencies:

bash
Copy code
python -m venv env
source env/bin/activate  # For Windows: use env\Scripts\activate
pip install -r requirements.txt
CREMA-D DATASET
the dataset can be obtained from the following link https://www.kaggle.com/ejlok1/cremad

Loading the audio files
the audio wav files were uploaded using Librosa with sample rate 16,000 , some preprocessing was done on the audio before feature extraction and augmentation , scielnce was trimmed and padding was added to make all audio files 3s

Feature extraction
for the 1D model features as zero crossing rate , energy , rms , mfcc(Mel Frequency Cepstral Coefficients) and cstft ( Chroma short time frequency transform) are extracted, while for 2D model the feature space is Mel spectrogram of the audio.

Augmentation
some audio augmentation was done for the feature space of 1D model : shift and noise were added while for 2D model: frequency mask for the mel spectrogram was added , augmentation could have been done before generation of the mel spectrogram such as adding noise , pitch or other features.

1D model Results
Multiple trials were done but the best results were obtained using 80:20 splitting ratio for training set and test set respectively , validation is 10% , the results obtained for the final model are validation Accuracy : 50.5% test accuracy : 51.2%

2D model Results
After several ttrials batch size 16 and 1000 epoch using RMSprop optimizer produced the best results on the current model with splittig ratio 70:30 for the training and testing with 5% validation set the following results where obtained Validation Accuracy: 56.3% Test Accuracy: 57.09%

Results and Insights
1D CNN Model
Validation Accuracy: 51.00%
Test Accuracy: 50.37%
Best Classified Emotion: Anger
Most Challenging Emotion: Fear
2D CNN Model
Validation Accuracy: 56.32%
Test Accuracy: 57.09%
Best Classified Emotion: Sad
Most Challenging Emotion: Disgust
Performance metrics such as precision, recall, F1-score, and confusion matrices are discussed in detail in the Report.pdf.

Key Libraries and Dependencies
Core Libraries:
librosa (Audio processing)
tensorflow (Deep learning models)
numpy, pandas, matplotlib (Data handling and visualization)
Install dependencies with:
bash
Copy code
pip install -r requirements.txt
References
Crema Dataset: Official Dataset Page (Replace with actual link)
Methodologies for SER with CNNs
For further details, refer to the project report included in this repository.