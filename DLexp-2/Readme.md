# Email Spam Classification Using Artificial Neural Network (ANN)

## Objective
Develop an Artificial Neural Network (ANN) model to classify text messages as Spam or Non-Spam (Ham) using the SMS Spam Collection dataset.

## Dataset
- **Dataset:** SMS Spam Collection Dataset (UCI Machine Learning Repository)
- **Total Messages:** 5,574
- **Spam Messages:** 747
- **Non-Spam (Ham) Messages:** 4,827
- **Features:** Text messages
- **Target Classes:** Spam (1) and Ham (0)

## Technologies Used
- Python
- TensorFlow / Keras
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Concepts Covered
- Data Preprocessing
- Text Cleaning
- Feature Extraction using TF-IDF
- Artificial Neural Network
- Activation Functions (ReLU and Sigmoid)
- Backpropagation
- Binary Classification
- Confusion Matrix
- Precision, Recall and Accuracy

## Implementation Steps
1. Import the required Python libraries.
2. Download and load the SMS Spam Collection dataset.
3. Explore and visualize the dataset.
4. Preprocess and clean text messages.
5. Convert text into numerical features using TF-IDF.
6. Split the dataset into training and testing sets.
7. Build the Artificial Neural Network architecture.
8. Compile the model using Adam optimizer and binary crossentropy loss.
9. Train the ANN using backpropagation.
10. Predict whether messages are Spam or Non-Spam.
11. Evaluate the model using accuracy, precision, recall and confusion matrix.

## ANN Architecture
- **Input Layer:** TF-IDF feature vectors
- **Hidden Layer:** Dense layer with ReLU activation
- **Output Layer:** 1 neuron with Sigmoid activation

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- Confusion Matrix


## How to Run
1. Open the notebook in Google Colab.
2. Execute the cells sequentially.
3. The dataset will be downloaded automatically from the UCI repository.
4. Run all preprocessing, training and evaluation steps.

## Expected Outcome
The trained ANN model will classify incoming text messages into Spam or Non-Spam categories and evaluate its performance using classification metrics.

## Repository Structure
```text
ANN-Email-Spam-Classification/
│
├── ANN_Experiment_2_Spam_Classification.ipynb
├── README.md
```

## Dataset Source
[UCI SMS Spam Collection Dataset](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)

## Author
Abhiral Jain
