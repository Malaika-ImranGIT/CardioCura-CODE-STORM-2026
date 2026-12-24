# CardioCura 🫀
### AI-Powered Multilingual Cardiovascular Health Assessment Platform

**CODE STORM 2026 | Health and Well-Being Track**

CardioCura is an AI-powered multilingual cardiovascular health assessment platform designed to improve access to preliminary healthcare information, particularly for people in rural and underserved areas of Pakistan.

It combines Machine Learning, Deep Learning, symptom-based assessment, and multilingual interaction to support cardiovascular health awareness and preliminary risk assessment.

## 🌍 Our Mission

To reduce language and healthcare accessibility barriers by providing an accessible digital platform that supports early cardiovascular health awareness and informed healthcare decisions.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🗣️ Multilingual Chatbot | Supports English, Urdu, Punjabi, and Saraiki |
| 💬 Symptom-Based Assessment | Symptom input with relevant disease information |
| 🤖 ML Heart Risk Prediction | Random Forest Classifier for cardiovascular risk assessment |
| 📊 Clinical Rule Engine | Additional assessment using clinical risk indicators |
| 🫀 ECG Image Classification | Deep Learning-based ECG analysis using MobileNetV2 |
| 🎤 Voice Input | Speech recognition in four languages |
| 📱 PWA Support | Installable on supported Android devices |
| 🔒 Privacy Focused | Designed to avoid storing patient health assessment data |

## 🩺 Three Assessment Pathways

### 1. Symptom-Based Assessment
Users describe their symptoms through a conversational interface and receive relevant preliminary disease information and health guidance.

### 2. Clinical Data-Based Risk Assessment
The platform analyzes clinical and lifestyle information using a Random Forest Classifier, supported by a clinical rule engine, to estimate cardiovascular risk.

### 3. ECG Image Classification
Users upload ECG images for AI-powered classification using a MobileNetV2-based Deep Learning model.

The system generates preliminary classification results to support cardiovascular health awareness.

## 🌐 Multilingual Accessibility

CardioCura supports four languages:

- English
- Urdu (اردو)
- Punjabi (پنجابی)
- Saraiki (سرائیکی)

This multilingual approach helps people from diverse linguistic backgrounds access and understand cardiovascular health information more easily.

## 🏗️ System Architecture

```text
       USER INPUT
 Text / Voice / Clinical Data / ECG
                |
                v
        INPUT PROCESSING
                |
       +--------+--------+
       |        |        |
       v        v        v
    SYMPTOM  CLINICAL   ECG IMAGE
   ASSESSMENT   DATA    CLASSIFICATION
       |        |        |
       v        v        v
    DISEASE   RANDOM    MOBILENETV2
   INFORMATION FOREST   DEEP LEARNING
              CLASSIFIER
                |
                v
       ASSESSMENT RESULTS
                |
                v
       MULTILINGUAL OUTPUT
                |
                v
          USER INTERFACE
```

## 🧠 AI and Machine Learning

### Cardiovascular Risk Prediction
- Random Forest Classifier.
- Clinical and lifestyle feature analysis.
- SMOTE for handling class imbalance during model development.
- Additional rule-based clinical risk checks.

**Reported model accuracy: 88%**

### ECG Image Classification
- MobileNetV2 architecture.
- TensorFlow and Keras.
- ECG image preprocessing using OpenCV.

**Reported overall accuracy: 89%**

*Reported performance reflects model evaluation during development and does not establish clinical validation or diagnostic accuracy.*

## 🛠️ Technology Stack

**Backend**
- Python 3.x
- Flask
- Scikit-learn
- XGBoost (if used in the application)
- TensorFlow and Keras
- Pandas and NumPy
- OpenCV
- Joblib
- SMOTE
- deep-translator

**Frontend**
- HTML5
- CSS3
- Bootstrap 4
- JavaScript
- jQuery
- Font Awesome

**Additional Technologies**
- Google Translate API
- Web Speech API
- Progressive Web App (PWA)
- Service Worker
- ngrok for temporary HTTPS access

## 📁 Project Structure

```text
CardioCura/
│
├── app.py
├── index.html
├── about.html
├── doctor.html
├── patient.html
├── chat.html
├── contact.html
├── blog.html
│
├── requirements.txt
├── README.md
│
├── models/
│   ├── xgboost_heart_risk_model.pkl
│   └── final_heart_disease_model.h5
│
├── static/
│   ├── images/
│   ├── css/
│   │   ├── mstyle.css
│   │   └── style.css
│   ├── js/
│   │   └── main.js
│   ├── manifest.json
│   └── sw.js
│
├── dataset/
│   └── [Dataset files]
│
└── contact.csv
```

*The structure represents the main project organization. Refer to the repository for the actual included files.*

## 📊 Datasets and Data Sources

CardioCura uses multiple datasets for model development, training, and evaluation:

- **ECG Dataset:** Sourced from Kaggle for ECG image classification.
- **Clinical/Lab Dataset:** Sourced from Kaggle for cardiovascular risk assessment.
- **Synthetic Heart Disease Dataset:** AI-generated synthetic data used for model development and testing.

### Clinical Features

The cardiovascular risk assessment considers relevant clinical and lifestyle indicators, including:

- Demographic information: Age, sex, and BMI.
- Vital signs: Blood pressure, heart rate, cholesterol, and triglycerides.
- Lifestyle: Smoking, alcohol, physical activity, diet, sleep, and stress.
- Medical history: Diabetes, family history, obesity, and previous heart problems.

## ⚙️ Installation and Setup

### Prerequisites
- Python 3.9 or above
- pip
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

**Windows**
```bash
venv\Scripts\activate
```

**Mac/Linux**
```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Required Files

- Place the trained ML model in the `models/` directory.
- Place the ECG model as `final_heart_disease_model.h5`.
- Configure the required dataset files and directories.
- Set up any required API credentials or environment variables.

### Step 5: Run the Application

```bash
python app.py
```

### Step 6: Open in Browser

```text
http://127.0.0.1:5000
```

## 📱 Mobile Accessibility

CardioCura includes Progressive Web App functionality, allowing users to access the platform through supported mobile browsers and install it on their home screens.

## 🚀 CODE STORM 2026 Submission

This repository presents the CardioCura submission edition for CODE STORM 2026 under the Health and Well-Being track.

It builds upon earlier project development, with competition-period improvements and refinements documented separately.

**Development updates:**
- [Add actual improvements completed during CODE STORM 2026.]

## 🔮 Future Scope

- Improved accessibility for rural communities.
- Expanded multilingual health education.
- Further model evaluation and validation.
- Integration with digital healthcare services.
- Collaboration with qualified healthcare professionals.

## ⚕️ Medical Disclaimer

CardioCura is intended for educational and preliminary health assessment purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment. Users should consult qualified healthcare professionals regarding cardiovascular concerns. Emergency symptoms require immediate medical attention.

## 👩‍💻 Project Information

**Project:** CardioCura  
**Competition:** CODE STORM 2026  
**Track:** Health and Well-Being  
**Developer:** Malaika Imran

---

*Building accessible digital healthcare solutions through AI and innovation.*
