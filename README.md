# 🌸 FlowPilot AI – Intelligent Data Analytics & Visualization Platform
 live link:   https://drive.google.com/file/d/1Wf50_131Q0h3LfgjxpAds7Uv5VqLno1M/view?usp=drive_link

<p align="center">
  <strong>Turn Raw Data into Meaningful Insights.</strong>
  <br/>
  Explore, analyze, visualize, and understand your datasets with an interactive analytics dashboard.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-Data%20Processing-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-Build%20Tool-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
</p>

---

## 🌷 Overview

**FlowPilot AI** is a modern, web-based data analytics and visualization platform designed to make data analysis simple, accessible, and interactive.

It allows users to upload CSV and Excel datasets, explore statistical summaries, identify data quality issues, generate interactive visualizations, and ask questions about their data through an intuitive dashboard.

Built using React, FastAPI, and Python, FlowPilot AI combines powerful data processing capabilities with a clean and responsive user interface.

The platform uses Python-based data processing and rule-based analytics, eliminating the need for paid external AI API services.

## ✨ Key Features

| Feature | Description |
|---|---|
| 📁 Dataset Upload | Upload and analyze CSV and Excel files. |
| 📊 Interactive Visualizations | Generate bar, line, area, pie, and scatter charts. |
| 📈 Statistical Summary | Explore dataset dimensions, statistics, and key metrics. |
| 🔍 Data Quality Analysis | Identify missing values and duplicate records. |
| 💡 Automated Insights | Discover meaningful observations from your datasets. |
| 💬 Ask Your Data | Ask questions and receive answers using rule-based logic. |
| 📥 Data Export | Download processed datasets. |
| 🎨 Modern Dashboard | Enjoy a responsive dashboard with an elegant rose-pink theme. |

## 🖥️ Technology Stack

**Frontend**
- React.js
- Vite
- JavaScript
- CSS
- Recharts
- Axios
- Lucide React

**Backend**
- Python
- FastAPI
- Pandas
- NumPy
- OpenPyXL
- Uvicorn

**Development Tools**
- Visual Studio Code
- Git & GitHub
- npm
- Python Virtual Environment

## 🏗️ Project Architecture

```text
FlowPilot-AI/
│
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── engine.py
│   │   └── schemas.py
│   │
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── style.css
│   │
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

Follow these steps to run FlowPilot AI locally.

### Prerequisites

Make sure you have installed:

- Python 3.10 or later
- Node.js and npm
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/SREYA6235/FlowPilot-AI.git
```

### 2. Navigate to the Project

```bash
cd FlowPilot-AI
```

### 3. Configure the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI development server:

```bash
uvicorn app.main:app --reload
```

Backend URL: http://127.0.0.1:8000

API Documentation: http://127.0.0.1:8000/docs

### 4. Configure the Frontend

Open a second terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

http://localhost:5173

## 🔄 How FlowPilot AI Works

1. **Upload Dataset:** Select and upload a CSV or Excel file.
2. **Process Data:** The FastAPI backend processes the dataset using Python and Pandas.
3. **Explore Statistics:** View dataset information, dimensions, and statistical summaries.
4. **Analyze Data Quality:** Identify missing values and duplicate records.
5. **Generate Visualizations:** Select columns and create interactive charts.
6. **Ask Questions:** Use the Ask Your Data feature to explore information through natural-language-style questions handled by rule-based logic.
7. **Export Results:** Download your processed dataset.

## 🔐 Privacy & Data Handling

- No paid OpenAI API or external LLM is required.
- Data analysis is performed using Python-based processing and rule-based analytics.
- Uploaded dataset state is currently maintained in backend memory.
- The application is designed for local development and analysis.

**Note:** Avoid uploading confidential or sensitive datasets. Backend in-memory data may not persist across server restarts.

## 🎯 Project Objectives

FlowPilot AI aims to simplify the data analysis process by bringing essential analytical capabilities into one easy-to-use platform.

The project focuses on:

- Making data exploration accessible to everyone.
- Reducing manual effort in understanding datasets.
- Presenting complex information through interactive visualizations.
- Identifying data quality issues efficiently.
- Providing automated insights without depending on paid AI services.

## 🚀 Future Enhancements

- Advanced predictive analytics.
- More customizable visualization options.
- AI-powered conversational data analysis.
- Dashboard customization and report generation.
- Support for additional dataset formats.

## 🎬 Project Demo

Experience FlowPilot AI through the live working project demonstration:

<p align="center">
  <a href="https://drive.google.com/file/d/1Wf50_131Q0h3LfgjxpAds7Uv5VqLno1M/view?usp=drive_link">
    <img src="https://img.shields.io/badge/▶_Watch_Project_Demo-FF4F87?style=for-the-badge&logo=google-drive&logoColor=white" />
  </a>
</p>

## 👩‍💻 Developed By

**Swetha T.**

Passionate about software development, full-stack technologies, and building practical solutions that simplify real-world problems.

---

<p align="center">
  🌸 <strong>FlowPilot AI</strong>
  <br/>
  <i>Explore Data. Discover Insights. Make Better Decisions.</i>
  <br/><br/>
  ⭐ If you find this project interesting, consider giving it a star!
</p>
