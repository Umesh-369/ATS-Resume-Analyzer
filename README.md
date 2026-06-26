<p align="center">
  <img src="https://img.icons8.com/fluency/96/artificial-intelligence.png" alt="ATS Logo" width="96" height="96"/>
</p>

<h1 align="center">ATS — AI Resume Architect</h1>

<p align="center">
  <em>Intelligent resume analysis powered by Google Gemini 2.5 Flash</em>
</p>

<p align="center">
  <a href="#features"><img src="https://img.shields.io/badge/AI_Powered-Gemini_2.5-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini 2.5"/></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/Backend-Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask"/></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/Frontend-TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge" alt="License"/></a>
</p>

<br/>

<p align="center">
  <img src="https://user-images.githubusercontent.com/placeholder/ats-demo.gif" alt="ATS Demo" width="800"/>
</p>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Configuration](#configuration)
  - [Running the App](#running-the-app)
- [API Reference](#-api-reference)
- [Project Structure](#-project-structure)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🔍 Overview

**ATS (AI Resume Architect)** is a full-stack web application that leverages **Google's Gemini 2.5 Flash** AI model to intelligently analyze resumes against job descriptions. It acts as a smart Applicant Tracking System that provides candidates with actionable insights to optimize their resumes for better job matching.

> Upload your resume, paste a job description, and instantly receive a detailed compatibility report — complete with match percentage, skill gap analysis, strengths, and personalized improvement suggestions.

---

## ✨ Features

| Feature | Description |
|:--------|:------------|
| 🤖 **AI-Powered Parsing** | Uses Gemini 2.5 Flash to intelligently extract skills, experience, education, and tools from resumes |
| 📄 **PDF Resume Upload** | Drag-and-drop or click-to-upload PDF resume support |
| 🎯 **ATS Match Scoring** | Generates a 0–100 match percentage between resume and job description |
| ✅ **Skill Gap Analysis** | Identifies matching skills and highlights missing ones |
| 💪 **Strengths Report** | Highlights candidate strengths relative to the role |
| 🚀 **Improvement Suggestions** | Provides actionable recommendations to improve resume fit |
| 🎨 **Cinematic UI** | Stunning dark-themed interface with particle animations, glassmorphism, and smooth transitions |
| 📱 **Responsive Design** | Fully responsive layout that works across desktop, tablet, and mobile |

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENT (Browser)                     │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  PDF Upload   │  │  JD Input    │  │  Results UI  │  │
│  └──────┬───────┘  └──────┬───────┘  └──────▲───────┘  │
│         │                 │                  │          │
│         └────────┬────────┘                  │          │
│                  │ POST /analyze             │          │
└──────────────────┼───────────────────────────┼──────────┘
                   │                           │
                   ▼                           │
┌──────────────────────────────────────────────┤──────────┐
│                 FLASK SERVER                 │          │
│                                              │          │
│  ┌────────────┐  ┌────────────┐  ┌──────────┴───────┐  │
│  │ PDF Parser │  │ Resume     │  │  JSON Response    │  │
│  │ (PyPDF2)   │──│ Parser     │──│  Builder          │  │
│  └────────────┘  │ (Gemini)   │  └──────────────────┘  │
│                  └─────┬──────┘                         │
│                        │                                │
│  ┌─────────────┐  ┌────┴──────┐                        │
│  │ JD Parser   │──│ ATS Match │                        │
│  │ (Gemini)    │  │ Engine    │                        │
│  └─────────────┘  │ (Gemini)  │                        │
│                   └───────────┘                        │
└────────────────────────────────────────────────────────┘
                        │
                        ▼
            ┌───────────────────────┐
            │   Google Gemini API   │
            │   (2.5 Flash Model)   │
            └───────────────────────┘
```

---

## 🛠 Tech Stack

<table>
  <tr>
    <th>Layer</th>
    <th>Technology</th>
    <th>Purpose</th>
  </tr>
  <tr>
    <td><strong>Backend</strong></td>
    <td>Python, Flask</td>
    <td>REST API server, request handling, file management</td>
  </tr>
  <tr>
    <td><strong>AI Engine</strong></td>
    <td>Google Gemini 2.5 Flash</td>
    <td>Resume parsing, JD analysis, ATS matching</td>
  </tr>
  <tr>
    <td><strong>PDF Processing</strong></td>
    <td>PyPDF2</td>
    <td>Text extraction from uploaded PDF resumes</td>
  </tr>
  <tr>
    <td><strong>Frontend</strong></td>
    <td>HTML5, Tailwind CSS, JavaScript</td>
    <td>Responsive UI with cinematic design</td>
  </tr>
  <tr>
    <td><strong>Icons</strong></td>
    <td>Lucide Icons</td>
    <td>Beautiful, consistent iconography</td>
  </tr>
  <tr>
    <td><strong>Markdown</strong></td>
    <td>Marked.js</td>
    <td>Rendering AI-generated markdown responses</td>
  </tr>
</table>

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.8+** — [Download](https://www.python.org/downloads/)
- **pip** — Python package manager (included with Python)
- **Google Gemini API Key** — [Get your API key](https://aistudio.google.com/apikey)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/ATS.git
   cd ATS
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv .venv
   ```

3. **Activate the virtual environment**

   - **Windows:**
     ```bash
     .venv\Scripts\activate
     ```
   - **macOS/Linux:**
     ```bash
     source .venv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install flask google-genai PyPDF2
   ```

### Configuration

Open `main.py` and replace the API key with your own Google Gemini API key:

```python
client = genai.Client(api_key="YOUR_GEMINI_API_KEY_HERE")
```

### Running the App

```bash
python main.py
```

The application will start on **http://localhost:8080**

```
 * Running on http://127.0.0.1:8080
 * Debug mode: on
```

Open your browser and navigate to `http://localhost:8080` to start analyzing resumes! 🎉

---

## 📡 API Reference

### `POST /analyze`

Analyzes a resume against a job description using AI.

**Request:**
| Parameter | Type | Location | Required | Description |
|:----------|:-----|:---------|:---------|:------------|
| `resume` | File (PDF) | Form Data | ✅ | The candidate's resume in PDF format |
| `job_description` | String | Form Data | ✅ | The target job description text |

**Response:**
```json
{
  "parsed_resume": "• Skills: Python, Flask, ...\n• Experience: ...",
  "parsed_job_description": "• Required Skills: ...\n• Responsibilities: ...",
  "ats_result": "### Match Percentage: 78%\n### Matching Skills: ...\n### Missing Skills: ..."
}
```

**Error Responses:**
| Status | Message |
|:-------|:--------|
| `400` | `Resume PDF is required` |
| `400` | `Job description is required` |

---

## 📁 Project Structure

```
ATS/
├── main.py                 # Flask application & API routes
├── README.md               # Project documentation
├── templates/
│   ├── index.html          # Frontend template (alternate)
│   └── index1.html         # Main frontend template (active)
├── uploads/                # Uploaded PDF resumes (auto-created)
└── .venv/                  # Python virtual environment
```

---

## 🖼 Screenshots

<details>
<summary><b>🏠 Landing Page</b> — Click to expand</summary>
<br/>
<p>A cinematic dark-themed landing page with particle animation background, glassmorphism panels, and a clean two-column layout for resume upload and job description input.</p>
</details>

<details>
<summary><b>📊 Analysis Results</b> — Click to expand</summary>
<br/>
<p>Three-column results dashboard showing parsed resume profile, ATS scorecard with match percentage, and detailed job analysis — all rendered with rich markdown formatting and color-coded sections.</p>
</details>

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create** your feature branch
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Commit** your changes
   ```bash
   git commit -m "feat: add amazing feature"
   ```
4. **Push** to the branch
   ```bash
   git push origin feature/amazing-feature
   ```
5. **Open** a Pull Request

### Development Guidelines

- Follow [PEP 8](https://pep8.org/) for Python code
- Use meaningful commit messages following [Conventional Commits](https://www.conventionalcommits.org/)
- Add docstrings to new functions
- Test your changes locally before submitting

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <sub>Built with ❤️ and powered by <b>Google Gemini AI</b></sub>
</p>

<p align="center">
  <a href="#ats--ai-resume-architect">⬆ Back to Top</a>
</p>
