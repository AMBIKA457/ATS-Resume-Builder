# AI ATS Resume Builder

A Streamlit application that generates an ATS-friendly resume from user-provided details, compares it with a job description, highlights missing keywords and provides a PDF download.

## Features

- Structured form for personal details, summary, skills, experience, education, projects and certifications
- AI-generated professional resume using a Groq-hosted Llama model
- Keyword-based ATS score against a pasted job description
- Missing-keyword list for targeted resume improvement
- PDF generation and download

## Tech Stack

- Python
- Streamlit
- Groq API (Llama 3.3 70B)
- ReportLab
- python-dotenv

## Run Locally

```bash
git clone https://github.com/AMBIKA457/ATS-Resume-Builder.git
cd ATS-Resume-Builder
python -m venv .venv
# Activate the virtual environment for your operating system, then:
pip install streamlit groq reportlab python-dotenv
streamlit run app.py
```

Create a local `.env` file containing `GROQ_API_KEY=your_key_here`. Never commit your API key.

> Note: `requirements.txt` is currently empty in this repository; use the install command above until it is updated.

## How It Works

1. Enter your career details and paste a target job description.
2. The LLM rewrites the content into a structured, ATS-friendly resume.
3. A keyword check produces an ATS score and missing keywords.
4. Download the generated resume as a PDF.

## Roadmap

- Fill `requirements.txt` and add a `.env.example`
- Section-wise keyword suggestions
- DOCX export and multiple resume templates
- Automated tests for scoring and PDF generation

## Author

**Ambika Prasad Tiwari** — GitHub: https://github.com/AMBIKA457
