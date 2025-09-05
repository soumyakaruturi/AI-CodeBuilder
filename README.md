
# AI CodeBuilder

AI CodeBuilder is an interactive application that uses Google’s Generative AI models to generate code snippets based on user prompts. It provides a simple Streamlit-based interface and supports multiple programming languages, making it useful for learning, prototyping, and quick development assistance.

---

## Features

* 🔹 **AI-Powered Code Generation** – Generate code in different languages using Google’s Gemini model.
* 🔹 **Streamlit Web App** – Clean, user-friendly interface.
* 🔹 **Environment-Based Config** – Uses `.env` for API key management.
* 🔹 **Test Script** – Quick CLI script (`test.py`) to check API connectivity.

---

## Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/AI-CodeBuilder.git
cd AI-CodeBuilder
```

### 2. Create and activate virtual environment

```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # On Windows (PowerShell)
source .venv/bin/activate      # On macOS/Linux
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configure API Key

Create a `.env` file in the project root and add your key:

```
GOOGLE_API_KEY=your_api_key_here
```

Alternatively (PowerShell, temporary session only):

```powershell
$env:GOOGLE_API_KEY="your_api_key_here"
```

---

## Running the Project

### Streamlit App

```bash
python -m streamlit run app.py
```

Then open the displayed `http://localhost:8501` in your browser.

### Test Script

```bash
python test.py
```

This will generate and print code in the terminal for a sample prompt.

---

## Project Structure

```
AI CodeBuilder/
│── app.py          # Streamlit application
│── test.py         # CLI test script
│── requirements.txt # Project dependencies
│── .env            # Environment variables (not to be committed)
│── .venv/          # Virtual environment (ignore in Git)
```

---

## Requirements

* Python 3.8+
* Google Generative AI API key
* Streamlit
