# 🖊️ Handwritten Digit Recognition using CNN (MNIST)

A deep learning project that recognizes handwritten digits (0–9) using a **Convolutional Neural Network (CNN)** built with TensorFlow/Keras. The model is trained on the MNIST dataset and predicts the digit from an input image.

---

## 📖 Project Overview

This project demonstrates the implementation of a Convolutional Neural Network (CNN) for handwritten digit classification. The model is trained on the MNIST dataset, which contains thousands of grayscale images of handwritten digits. It can accurately classify digits from **0 to 9**.

---

## 🚀 Features

- Handwritten digit recognition
- CNN-based image classification
- Automatic loading of the MNIST dataset
- Image preprocessing
- Model training and evaluation
- Prediction on new images
- Implemented in Jupyter Notebook

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn
- Pillow
- Jupyter Notebook

---

## 📂 Project Structure

```
MNIST-Handwritten-Digit-Recognition/
│
├── Mnist.ipynb
├── model.keras
├── requirements.txt
├── README.md
└── sample_images/      (Optional)
```

---

## 📊 Dataset

This project uses the **MNIST Handwritten Digit Dataset**, which is automatically available through TensorFlow/Keras.

Dataset Information:

- 60,000 Training Images
- 10,000 Testing Images
- Image Size: 28 × 28 pixels
- Number of Classes: 10 (Digits 0–9)

---

## 🧠 CNN Architecture

The CNN model consists of:

- Convolutional Layers
- Max Pooling Layers
- Flatten Layer
- Fully Connected (Dense) Layers
- Softmax Output Layer

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/janathiru25/MNIST-Handwritten-Digit-Recognition.git
```

Move into the project directory:

```bash
cd MNIST-Handwritten-Digit-Recognition
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Mnist.ipynb
```

Run all cells to train the model and make predictions.

---

## 💾 Saving the Model

Save the trained model using:

```python
model.save("model.keras")
```

Load the saved model later using:

```python
from tensorflow.keras.models import load_model

model = load_model("model.keras")
```

---

## 📈 Model Performance

The CNN model is trained on the MNIST dataset and is capable of achieving high accuracy for handwritten digit classification.

---

## 🎯 Future Improvements

- Real-time digit recognition using a webcam
- Web application using Streamlit
- Mobile application integration
- Hyperparameter tuning for improved performance
- Experiment with advanced CNN architectures

---

## 🤝 Contributing

Contributions are welcome!

Feel free to fork this repository, improve the project, and submit a pull request.

---

## 📜 License

This project is intended for educational and learning purposes.

---

## 👩‍💻 Author

**Jananapriya Jana**

- GitHub: https://github.com/janathiru25
- LinkedIn: *(Add your LinkedIn profile here)*

---

⭐ If you found this project useful, please consider giving it a **Star** on GitHub.
