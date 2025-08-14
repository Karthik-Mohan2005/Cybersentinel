AI-Based Multi-Domain Cybersecurity Threat Detection System

Overview
This project is an **all-in-one AI-driven cybersecurity detection platform** capable of identifying **multiple cyber threat categories** in real-time.  
Each threat type is powered by a **specialized machine learning or deep learning model** tailored to its dataset characteristics, and a **stacked ensemble** produces the final unified decision.

---

Threat Types Covered
| Threat Type                     | Dataset Used                                                                                  | Algorithm(s) Used                                  |
|---------------------------------|----------------------------------------------------------------------------------------------|----------------------------------------------------|
| Phishing (Email & URL)**      | [Web Page Phishing Detection Dataset – Kaggle](https://www.kaggle.com/datasets/shashwatwork/web-page-phishing-detection-dataset) | LightGBM / XGBoost                                 |
| Unauthorized Access / Brute-Force** | [Cybersecurity Intrusion Detection Dataset – Kaggle](https://www.kaggle.com/datasets)      | Random Forest, Logistic Regression                 |
| Malware / Ransomware**        | [Virus-MNIST – Kaggle](https://www.kaggle.com/datasets)                                      | MobileNetV2 (CNN)                                  |
| Insider Threats**             | [Login Data Set for Risk-Based Authentication – Kaggle](https://www.kaggle.com/datasets)     | CatBoost / LightGBM                                |
| Data Exfiltration**           | Cybersecurity Intrusion Detection Dataset (reuse)                                            | Gradient Boosting, Random Forest                   |
| Web & API Exploits**          | [Phishing & Benign Email Dataset – Kaggle](https://www.kaggle.com/datasets)                  | XGBoost / LGBM                                     |
| Cloud & IoT Threats**         | [NF-UQ-NIDS-v2 Sample – Kaggle](https://www.kaggle.com/datasets/yoganandparab/nf-uq-nids-v2-sample) | LightGBM                                           |
| AI/ML Adversarial Attacks**   | Offline Simulation (FGSM on CIFAR-10)                                                        | CNN + Adversarial Training                         |
| Physical / USB Threats**      | [USB-IDS-1 – Kaggle](https://www.kaggle.com/datasets)                                        | Random Forest, Logistic Regression                 |

---

System Architecture
1. Data Layer** – Multiple datasets from Kaggle & offline simulations.
2. Preprocessing Module** – Threat-specific cleaning, feature engineering, encoding.
3. Threat Models** – One ML/DL model per threat type:
   - Tabular → LightGBM, CatBoost, XGBoost
   - Images → MobileNetV2, CNN
   - Text/URLs → Gradient Boosting, NLP-based models
4. Ensemble Layer** – Stacked ensemble combining per-threat predictions.
5. Inference API** – Real-time detection with low-latency model serving.
6. Explainability Layer** – SHAP/LIME explanations for auditability.

---

Key Features
- Multi-threat coverage** – Detects **9+ cyber threat categories** in one pass.
- Real-time inference** – Optimized for <100ms per request.
- High accuracy** – Threat-specific tuning to achieve **>90% accuracy**.
- Modular design** – Easy to plug in new threats/models.
- Explainable AI** – Transparent decisions for security teams.

---

Performance Metrics
- Accuracy**
- Precision / Recall / F1-score** (per threat type)
- Macro-averaged F1** (for imbalanced threats)
- Confusion Matrix** (for threat misclassification analysis)
- Latency** (for real-time deployment readiness)

---

Tech Stack
- Languages**: Python 3.11
- ML/DL Libraries**: LightGBM, XGBoost, CatBoost, scikit-learn, TensorFlow/Keras
- Data Processing**: Pandas, NumPy
- Model Persistence**: Joblib, LightGBM native format
- Visualization**: Matplotlib, Seaborn
- Deployment**: Flask/FastAPI (optional for real-time API)

---

Quickstart
Install dependencies

```bash
pip install -r requirements.txt
