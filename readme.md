# 🏥 MediReporter: AI-Powered Clinical Analysis

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-green.svg)](https://fastapi.tiangolo.com/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.1+-ee4c2c.svg)](https://pytorch.org/)
[![HuggingFace](https://img.shields.io/badge/Transformers-Hugging%20Face-ffcc00.svg)](https://huggingface.co/)

**MediReporter** is an intelligent healthcare NLP application designed to analyze clinical reports, generate concise medical summaries, and extract key medical entities (such as diseases, medications, and symptoms). 

Built with a robust backend using **FastAPI** and modern Deep Learning frameworks (**PyTorch**, **Hugging Face Transformers**), it drastically reduces the time required for medical professionals to extract clinical insights from lengthy reports.

---

## 📸 Dashboard Preview

![MediReporter Dashboard](ScreenShort/Image1.png)

*(A snapshot of the MediReporter interface processing a clinical report)*

---

## ✨ Key Features

- **📄 Document Parsing**: Supports automated text extraction from both raw Text files and clinical PDFs.
- **🧠 Medical Summarization**: Leverages fine-tuned **BART** to generate highly accurate, concise summaries of long clinical reports.
- **⚕️ Named Entity Recognition (NER)**: Uses **BioBERT / ClinicalBERT** and **spaCy** to extract critical medical entities (diseases, symptoms, procedures, and medications).
- **⚠️ Risk Assessment**: Identifies patient risk levels based on extracted entities and overall report sentiment.
- **⚡ High-Performance API**: RESTful API built with **FastAPI**, featuring built-in health checks, asynchronous processing, and timing middleware.

---

## 🛠️ Tech Stack

- **Backend Framework**: Python, FastAPI
- **Machine Learning & NLP**: PyTorch, Hugging Face Transformers, spaCy, Scikit-learn
- **Models Used**: `facebook/bart-large-cnn` (Summarization), `d4data/biomedical-ner-all` (Entity Recognition), Custom LSTM Seq2Seq
- **Deployment & Containerization**: Docker, Uvicorn

---

## 🚀 Getting Started (Local Development)

### 1. Clone the repository
```bash
git clone https://github.com/adityakumarsingh01/Medical-Report-Summarization.git
cd Medical-Report-Summarization
```

### 2. Set up a Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```

### 3. Install Dependencies
*Note: Due to the AI models used, PyTorch and Transformers are required.*
```bash
pip install -r requirements.txt
```

### 4. Run the Application
Start the FastAPI server via Uvicorn:
```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```
The API will be available at `http://localhost:8000`. 
Interactive API documentation is automatically generated at `http://localhost:8000/docs`.

---

## 🐳 Docker Support

MediReporter is fully containerized for easy deployment.

```bash
docker build -t medireporter .
docker run -p 7860:7860 medireporter
```
*Note: The Dockerfile is configured to expose port 7860 by default (compatible with Hugging Face Spaces).*

---

## 👨‍💻 Author

**Aditya Kumar Singh**
- **GitHub**: [@adityakumarsingh01](https://github.com/adityakumarsingh01)
- **LinkedIn**: [Aditya Kumar Singh](https://lnkd.in/p/gZ_yEreu)
