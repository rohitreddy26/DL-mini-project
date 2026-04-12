# Deep Emotional Analysis with Bidirectional LSTMs

## Project Overview
This project focuses on utilizing Bidirectional Long Short-Term Memory (BiLSTM) networks to detect psychological distress through deep emotional analysis. The model is designed to process sequential data, making it particularly beneficial for tasks involving natural language processing and sentiment analysis.

## Features
- **Bidirectional LSTMs:** Utilizes BiLSTM architecture for improved context understanding.
- **High Accuracy:** Achieves state-of-the-art performance on psychological distress detection tasks.
- **Comprehensive Dataset:** Trained on diverse datasets to enhance model robustness.
- **User-Friendly Interface:** Easy to use interface for deploying the model in real-world applications.

## Architecture
The architecture of the system is built upon a BiLSTM model, which is designed to capture long-term dependencies in text data. The model is composed of:
- Input Layer
- Embedding Layer
- Bidirectional LSTM Layer
- Fully Connected Output Layer

## Requirements
- Python 3.x
- TensorFlow or PyTorch for model implementation
- NumPy and Pandas for data handling
- Scikit-learn for preprocessing and evaluation
- Matplotlib for visualization

## Usage
To use this project:
1. Clone the repository: `git clone https://github.com/BudarajuJaswanth/DL-mini-project.git`
2. Install requirements: `pip install -r requirements.txt`
3. Train the model: `python train.py`
4. Use the model for predictions with: `python predict.py <input_data>`

## Results
The model demonstrates an accuracy of over 90% on the validation dataset, showcasing its effectiveness in real-time psychological distress detection.

## Explainability
This project emphasizes model explainability by integrating various techniques that allow users to understand the contributions of different features in the decision-making process. Key metrics and visualizations are provided for better interpretation of model predictions.