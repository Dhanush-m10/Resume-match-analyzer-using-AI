# Resume Match Analyzer Using AI

A Streamlit web app that compares a resume against a job description using Groq LLM and returns a structured ATS-style evaluation.

## Features

- Resume analysis with Groq model: llama-3.1-8b-instant
- Input methods for resume:
  - Paste resume text
  - Upload resume as PDF
  - Upload resume as image (PNG, JPG, JPEG) with OCR extraction
- Structured JSON-based scoring output
- Match percentage and detailed score breakdown
- Missing skills and improvement suggestions
- Hiring recommendation (Yes, Maybe, No)

## Project Structure

- app.py: Main Streamlit application
- requirements.txt: Python dependencies
- test.py: Test/scratch file (if used)
- .env: Local environment variables (not pushed to GitHub)

## Prerequisites

- Python 3.10+
- A valid Groq API key

## 1. Clone Repository

```bash
git clone https://github.com/Dhanush-m10/Resume-match-analyzer-using-AI.git
cd Resume-match-analyzer-using-AI
```

## 2. Create and Activate Virtual Environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## 4. Configure Environment Variable

Create a file named .env in the project root and add:

```env
GROQ_API_KEY=your_groq_api_key_here
```

## 5. Run the App

```bash
streamlit run app.py
```

Expected terminal output:

```text
You can now view your Streamlit app in your browser.
Local URL: http://localhost:8501
Network URL: http://<your-local-ip>:8501
```

Open http://localhost:8501 in your browser.

## 6. How to Use the App

1. Choose Resume Input Method:
   - Paste Text, or
   - Upload File
2. If Upload File is selected, upload one of:
   - PDF
   - PNG
   - JPG
   - JPEG
3. Paste Job Description on the right panel.
4. Click Analyze Resume.

## Output You Will See

After analysis, the app displays:

- Match Score: Percentage match between resume and job description
- Score Breakdown:
  - skills
  - experience
  - education
  - certifications
- Missing Skills: List of important skills not found
- Improvement Suggestions: Actionable suggestions to improve resume alignment
- Hiring Recommendation: Yes, Maybe, or No

If a resume file is uploaded:

- The app shows Resume file processed successfully when extraction works.
- A Preview extracted text section appears before analysis.

If extraction fails:

- The app shows a warning and suggests using a clearer image or pasted text.

## Troubleshooting

### Streamlit Connection Error

- Restart app:

```bash
streamlit run app.py
```

- Hard refresh browser: Ctrl + F5
- Ensure only one Streamlit instance is using port 8501

### API Key Errors

If you see Groq API key not found:

- Verify .env exists in project root
- Verify key name is exactly GROQ_API_KEY
- Restart Streamlit after updating .env

### OCR or Image Extraction Issues

- Use a clear, high-resolution image
- Ensure text is readable and not rotated heavily
- If OCR fails, use Paste Text mode

## Security Notes

- Never commit .env to GitHub
- Keep API keys private and rotate if exposed

## Tech Stack

- Streamlit
- Groq Python SDK
- python-dotenv
- pypdf
- Pillow
- rapidocr-onnxruntime
- numpy

## License

Use for educational and personal projects unless otherwise specified.
