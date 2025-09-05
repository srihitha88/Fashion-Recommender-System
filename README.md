# Fashion Recommender System 👗👕

A content-based image recommender system that suggests similar fashion items (shirts, dresses, shoes, etc.) based on an uploaded image.
It combines:
Deep Learning (ResNet50) → Feature extraction
K-Nearest Neighbors (KNN) → Finding visually similar images
Streamlit → Interactive web-based recommendations

---

## 🔧 Technologies Used
- **Python 3.x**
- **TensorFlow / Keras** → Pretrained ResNet50 model  
- **Scikit-learn** → Nearest Neighbors algorithm  
- **NumPy, OpenCV, PIL** → Image processing  
- **Streamlit** → Interactive web app  

---

## 📊 Dataset
- A folder of fashion product images stored in `images/` folder.  
- Preprocessed image embeddings are saved in:
  - `embeddings.pkl` → feature vectors of images  
  - `filenames.pkl` → corresponding image filenames  
🔹 You can replace the dataset with your own images (e.g., from Kaggle or custom datasets).

---

## 🚀 Project Overview
Fashion e-commerce platforms thrive on personalized recommendations. This project demonstrates how computer vision + machine learning can be used to build a 
recommender system that takes a clothing image as input and returns the top-5 visually similar products from the dataset.

---

## 🔍 How It Works
1.Feature Extraction → Uses ResNet50 (ImageNet weights) to extract 2048-dim features.
2.Normalization → Converts feature vectors to unit length.
3.Nearest Neighbors → Finds the top-5 most similar images using Euclidean distance.
4.Recommendation → Displays visually similar products in the UI.

---

## 🎯 Example Output
Uploaded Image → 👕 (Blue Shirt)
Recommendations → 5 most visually similar shirts from dataset.

---

## 🙌 Acknowledgements
Pretrained ResNet50 from Keras
Libraries: TensorFlow, Scikit-learn, Streamlit, OpenCV, NumPy, PIL
Dataset: Custom / Open-source fashion images
