# 🐝 Automated Bee Detection & Population Counting System

## 📌 Overview
An AI-powered Computer Vision system designed to automate the detection, classification, and population counting of **Queen and Worker bees** from high-resolution imagery. Built using **YOLOv8** enhanced with **SAHI (Slicing Aided Hyper Inference)**, this project solves the challenge of detecting small, densely packed objects in complex hive environments with high precision.

---

## ✨ Key Features
* **Multi-Class Detection:** Accurately classifies and detects Queen and Worker bees.
* **Small Object Detection (SAHI Integration):** Utilizes image slicing techniques during inference to significantly boost precision on small, overlapping subjects.
* **Automated Population Analytics:** Logs historical counts and population metrics into a lightweight **SQLite** database for tracking hive dynamics over time.
* **Secure Environment Handling:** Configured with environment variables to keep model paths, API endpoints, and credentials safe.

---

## 🛠️ Tech Stack
| Category | Technologies Used |
| :--- | :--- |
| **Core Frameworks** | Python, PyTorch |
| **Computer Vision & Detection** | YOLOv8, SAHI (Slicing Aided Hyper Inference), OpenCV |
| **Database & Logging** | SQLite |
| **Development Environment** | Google Colab, Jupyter Notebook |

---

## 🔒 Security & Best Practices
* **Zero Hardcoded Credentials:** Sensitive parameters, API tokens, and local database keys are loaded via environment variables (`.env` / Colab Secrets).
* **Git Versioning:** Large dataset files and `.env` configs are explicitly excluded using `.gitignore`.

---

## 🚀 Getting Started

### Prerequisites
Install the required dependencies:
```bash
pip install ultralytics sahi pytorch opencv-python python-dotenv
