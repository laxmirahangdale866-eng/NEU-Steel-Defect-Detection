# 🔩 NEU Steel Surface Defect Detection using CNN

## 📌 Project Overview

NEU Steel Surface Defect Detection is a Deep Learning project that uses Convolutional Neural Networks (CNN) to identify and classify defects in steel surfaces.

The project uses the NEU-DET dataset, which contains grayscale images of hot-rolled steel strips belonging to six different defect categories.

An interactive web application is developed using Streamlit to allow users to upload steel surface images and predict their defect categories.

## 🎯 Objectives

- Classify steel surface defects using CNN.
- Perform Exploratory Data Analysis (EDA).
- Visualize defect distribution and sample images.
- Evaluate model performance on test data.
- Build an interactive Streamlit application for predictions.

## 📂 Dataset

The NEU-DET dataset contains six defect classes:

1. Crazing (Cr)
2. Inclusion (In)
3. Patches (Pa)
4. Pitted Surface (PS)
5. Rolled-in Scale (RS)
6. Scratches (Sc)

**Image dimensions:** 200 × 200 pixels  
**Image type:** Grayscale

## 🛠️ Technologies Used

- Python
- TensorFlow & Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Streamlit
- CNN (Convolutional Neural Network)

## 🧠 Model Architecture

The CNN model consists of:

- Three Convolutional layers
- MaxPooling layers
- Flatten layer
- Dense layer with 128 neurons
- Dropout layer (0.5)
- Output layer with Softmax activation (6 classes)

**Optimizer:** Adam  
**Loss Function:** Sparse Categorical Crossentropy  
**Callbacks:** Early Stopping

## 📊 Exploratory Data Analysis

The project includes:

- Dataset distribution analysis
- Pixel intensity analysis
- Sample image visualization
- Class-wise image distribution
- Mean pixel intensity comparison

## 🌐 Streamlit Application

The application contains three main sections:

1. **Home:** Project introduction, dataset details and defect classes.
2. **EDA:** Dataset analysis, visualizations and sample images.
3. **Model & Prediction:** Model summary, test evaluation and image-based defect prediction.

## ⚙️ Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/NEU-Steel-Defect-Detection.git
```

### 2. Navigate to the project folder

```bash
cd NEU-Steel-Defect-Detection
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
python -m streamlit run app.py
```

## 📁 Required Files

Before running the application, make sure these files are available in the project directory:

- `app.py`
- `neu_defect_cnn.keras`
- `neu_preprocessed.npz`

**Note:** The trained model and preprocessed dataset are required to run the application. If they are too large for GitHub, provide download instructions or use Git LFS or external storage.

## 🔮 Future Improvements

- Improve classification accuracy.
- Add confusion matrix visualization.
- Deploy the application online.
- Improve prediction confidence visualization.
- Add more image augmentation techniques.

## 👩‍💻 Author

**Laxmi Rahangdale**

B.Tech – Computer Science and Engineering  
Specialization: Artificial Intelligence and Machine Learning

## ⭐ Acknowledgement

Dataset: NEU Surface Defect Database (NEU-DET).

If you find this project useful, consider giving it a ⭐ on GitHub!
