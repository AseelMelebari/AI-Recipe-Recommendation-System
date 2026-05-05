# 🍽️ AI Recipe Recommendation System

## 📌 Overview
This project is an end-to-end Artificial Intelligence system that recommends recipes based on ingredients detected from images.

The system uses a YOLOv8 object detection model to identify food ingredients, then matches them with a recipe dataset to suggest suitable meals.

The project demonstrates how computer vision can be combined with data processing to build a practical recommendation system.

---

## 🧠 Technologies Used
- Python  
- YOLOv8 (Ultralytics)  
- Pandas  
- Google Colab  
- Excel Dataset  

---

## ⚙️ Features
- Image-based ingredient detection using YOLOv8  
- Extraction of detected ingredient classes  
- Data processing and filtering of model outputs  
- Recipe matching based on detected ingredients  
- Generation of recommended recipes  
- Exporting results as an Excel file  

---

## 📥 Dataset
The dataset used in this project contains Arabic and international recipes.

It includes:
- Recipe names (Arabic & English)  
- Description  
- Cooking time and other metadata  

Note: The dataset does not include structured ingredient lists, so the description field is used for matching.

---

## 📊 Model Information
- Model: YOLOv8 (`last.pt`)  
- Task: Object Detection (Food Ingredients)  
- Classes: Multiple ingredient categories  

---

## 🔄 AI Pipeline
This project follows a complete AI workflow:

1. Image input  
2. Object detection (YOLOv8)  
3. Extract detected ingredient classes  
4. Filter relevant ingredients  
5. Match ingredients with recipe dataset  
6. Generate recipe recommendations  

---

## ▶️ How to Run

1. Open the notebook in Google Colab  
2. Upload the following files:
   - `last.pt`  
   - Test image  
   - `arabic_recipe_dataset.xlsx`  

3. Run all cells step by step:
   - Load model  
   - Run detection  
   - Extract ingredients  
   - Match recipes  

4. The system will:
   - Display detected ingredients  
   - Show recommended recipes  
   - Export results as an Excel file  

---

## 📈 Example Output
- Detected ingredients from the image  
- Filtered ingredient list  
- Top recommended recipes  
- Exported file: `cookfinder_recommendations.xlsx`  

---

## ⚠️ Limitations
- Model accuracy may decrease on complex or crowded images  
- Some misclassifications may occur due to dataset diversity  
- Ingredient matching is based on text similarity, not full semantic understanding  

---

## 🎯 Key Learnings
- Building an end-to-end AI system  
- Working with object detection models (YOLOv8)  
- Handling real-world imperfect model predictions  
- Data processing and feature extraction using Pandas  
- Integrating AI with practical applications  

---

## 🚀 Future Improvements
- Train a custom YOLO model with cleaner ingredient classes  
- Improve ingredient matching using NLP techniques  
- Build a web interface for user interaction  
- Deploy the system as an application  

---

## 👤 Author
Aseel Sami Ali Melebari  
Artificial Intelligence Student  
