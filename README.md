
<div align="center">

# CodeLens

### AI-Powered Code Intelligence & Developer Workspace

Understand, debug, optimize and secure your code with Generative AI.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

![Version](https://img.shields.io/badge/Version-1.0-8B5CF6)
![Status](https://img.shields.io/badge/Status-Active-success)
![Model](https://img.shields.io/badge/Model-GPT--OSS%2020B-blue)

</div>

---

## Overview

CodeLens is an AI-powered developer workspace that simplifies
source code analysis through a modern and responsive web interface.

The application integrates Groq's inference API and the GPT-OSS 20B
language model with a Python FastAPI backend to provide intelligent
code explanations, debugging suggestions, optimization recommendations,
documentation and security reviews.

## Application Preview

<div align="center">

<img src="screenshots/dashboard.png" alt="CodeLens AI Developer Workspace" width="100%">

*CodeLens — AI-powered source code analysis workspace*

</div>

---

## Key Features

| Feature | Description |
|---|---|
| Code Explanation | Understand source code, logic and functionality |
| AI Debugging | Identify bugs and suggest corrections |
| Code Optimization | Improve code efficiency and performance |
| Documentation | Generate comments and documentation |
| Security Review | Identify potential security vulnerabilities |
| Source Editor | Code editor with line numbering |
| File Upload | Import source code files directly |
| Markdown Rendering | Structured AI responses with formatted code blocks |
| Copy & Export | Copy code snippets and export analysis results |
| Keyboard Shortcuts | Execute analysis using Ctrl + Enter |
| Dynamic Port Allocation | Automatically select an available server port |
| Automatic Browser Launch | Open the workspace automatically |
| Error Handling | Detailed API errors and rate-limit diagnostics |
| Performance Tracking | Display analysis execution time |

---

## System Architecture

```mermaid
flowchart LR
    A[User] --> B[CodeLens Web Interface]
    B -->|REST API / JSON| C[FastAPI Backend]
    C -->|HTTPS Request| D[Groq API]
    D --> E[GPT-OSS 20B]
    E --> D
    D -->|AI Response| C
    C -->|JSON Response| B
    B --> F[Formatted AI Analysis]

    style B fill:#7C3AED,color:#fff
    style C fill:#009688,color:#fff
    style D fill:#F55036,color:#fff
    style E fill:#2563EB,color:#fff
```

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python, JavaScript |
| Frontend | HTML5, CSS3, JavaScript |
| Backend Framework | FastAPI |
| AI Model | GPT-OSS 20B |
| AI Inference Provider | Groq |
| API Architecture | REST API |
| Data Format | JSON |
| Application Server | Uvicorn |
| HTTP Client | Requests |
| Data Validation | Pydantic |
| Version Control | Git, GitHub |

---

## Project Structure

```text
CodeLens/
│
├── main.py
├── index.html
├── requirements.txt
├── .gitignore
├── README.md
│
└── screenshots/
    └── dashboard.png
```

## Installation and Setup

### Prerequisites

- Python 3.10 or higher
- Git
- Groq API key
- Internet connection

### Step 1: Clone the repository

```bash
git clone https://github.com/alta-f/CodeLens-AI-Code-Assistant.git
cd CodeLens-AI-Code-Assistant
```

### Step 2: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Configure the API key

Generate an API key from the Groq Console:

https://console.groq.com/keys

Windows CMD:

```cmd
set GROQ_API_KEY=your_api_key
```

Windows PowerShell:

```powershell
$env:GROQ_API_KEY="your_api_key"
```

Linux or macOS:

```bash
export GROQ_API_KEY="your_api_key"
```

### Step 4: Run the application

```bash
python main.py
```

The application automatically:

- Allocates an available local port.
- Starts the FastAPI server.
- Opens the CodeLens interface in the default browser.

---

## How It Works

1. Enter or upload source code.
2. Select an analysis mode.
3. Click **Analyze Code**.
4. The FastAPI backend validates the request.
5. The backend sends the request to the Groq API.
6. GPT-OSS 20B generates an analysis.
7. The frontend displays the formatted response.
8. Copy or export the generated results.

## API Reference

### Analyze Source Code

**Endpoint:** `POST /analyze`

**Content-Type:** `application/json`

### Example Request

```json
{
    "code": "print('Hello World')",
    "task": "Explain"
}
```

### Example Response

```json
{
    "answer": "This Python statement prints Hello World to the console."
}
```

### Supported Analysis Modes

- Explain
- Debug
- Optimize
- Comment
- Security review

---

## Security and Error Handling

- Environment-based API credential configuration.
- Backend request validation using Pydantic.
- API authentication error handling.
- Rate-limit diagnostics.
- Network connection error handling.
- Request timeout management.
- Dynamic server port allocation.
- Submitted source code is analyzed, not executed.

## Limitations

- Requires an active internet connection.
- Subject to Groq API usage limits.
- Submitted source code is transmitted to the Groq API.
- AI-generated suggestions may contain inaccuracies.
- Generated code and security recommendations require human verification.

## Future Enhancements

- Docker containerization
- Kubernetes deployment
- AWS cloud hosting
- CI/CD pipeline integration
- Automatic AI model fallback
- Application monitoring and logging
- Syntax highlighting
- Analysis history
- Multi-file code analysis

---

## Author

**Altaf **

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github)](https://github.com/alta-f)


---

<div align="center">

**CodeLens — Understand. Debug. Optimize. Secure.**

Built with Python, FastAPI and Generative AI.

⭐ Star this repository if you find it useful.

</div>
