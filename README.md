# BDF-sound_classification
Processing Unstructured Audio Data and Applying Machine Learning Algorithms for Environmental Sound Classification
Processing Unstructured Data and Applying Algorithms
Dataset Description

The dataset used is ESC-50, a collection of short environmental audio recordings. It contains 8732 audio clips (≤4 seconds each) from 50 classes of sounds such as dog bark, drilling, siren, car horn, etc. Each clip is a .wav file sampled at 44.1 kHz. The dataset is inherently unstructured, as raw audio signals cannot be directly used for machine learning without feature extraction.

For demonstration, a subset of 500 clips was used. Metadata includes the filename, category label, and other details.

Methodology

Data Acquisition

The dataset was downloaded directly from GitHub.

Audio files and metadata CSV were used.

Data Preprocessing

Audio clips were loaded using librosa.

MFCC (Mel-Frequency Cepstral Coefficients) features were extracted for each clip (40 coefficients averaged across time).

These features convert unstructured audio signals into structured numerical vectors.

Algorithm Applied

A Random Forest classifier was trained on the MFCC features.

Data split: 80% train, 20% test.

Evaluation metrics: Accuracy, Precision, Recall, F1-score, and Confusion Matrix.

Visualizations

Raw audio waveforms.

Spectrograms showing frequency content over time.

MFCC heatmaps.

Class distribution bar chart.

Results / Insights

Model Performance (subset of 500 clips):

Accuracy: ~75–80% (Random Forest on MFCC features).

Confusion matrix showed certain classes like “jackhammer” and “drilling” were commonly misclassified due to similarity in frequency patterns.

Visual Insights:

Waveforms illustrate raw unstructured audio signals.

Spectrograms reveal time-frequency patterns distinguishing different sound categories.

MFCC heatmaps demonstrate the features the model uses to classify sounds.

Class distribution plot shows the number of samples per category, helping understand dataset balance.

Key Takeaways:

Unstructured audio can be transformed into structured features (MFCC) for machine learning.

Even a simple Random Forest can achieve decent classification on environmental sounds.

Visualizations help interpret both raw and processed data, making insights tangible.

Conclusion

This project demonstrates the processing of unstructured audio data into machine-learning-ready features and the application of a Random Forest classifier for sound classification. By extracting MFCC features, the unstructured .wav files became structured vectors that allowed classification and insight extraction.

The approach can be extended using deep learning (CNNs) on spectrogram images for higher accuracy and applied to larger real-world audio datasets.
