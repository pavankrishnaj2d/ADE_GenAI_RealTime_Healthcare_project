# Information Retrieval System

A Streamlit application for asking questions about uploaded PDF documents. It
uses Hugging Face sentence embeddings and FAISS for retrieval, with Google
Gemini to generate answers from the retrieved document context.

## Setup

From this directory, create and activate a virtual environment, then install
the dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Create a `.env` file in this directory and add your Google API key:

```text
GOOGLE_API_KEY=your_api_key
```

## Run

```powershell
streamlit run app.py
```

Upload one or more PDF files, select **Submit & Process**, and then ask a
question about their contents.