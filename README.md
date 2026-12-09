# Resume Parser

An AI-powered resume parser and candidate-to-job-description matcher built with Python, Pydantic, and the Groq API.

## What It Does

`resume_parser.py` automates candidate screening in three steps:

1. **Job Description Extraction (`JobD`)** – Parses a job description into structured fields (`role`, `required_skills`, `preferred_skills`, `minimum_experience`, `education_requirements`, `responsibilities`).
2. **Resume Parsing (`Resume`)** – Reads `.pdf` and `.docx` resumes from the `resumes/` folder and extracts structured candidate details (contact info, total experience, skills, work/internship experience, education, projects, and certifications).
3. **Candidate Scoring (`MatchResult`)** – Compares each parsed resume against the job description, assigns a match score, and prints the top 2 and lowest 2 candidates.

## Project Structure

- `resume_parser.py` – Main script for job description parsing, resume extraction, and candidate scoring.
- `resumes/` – Sample `.pdf` and `.docx` resumes.
- `src/day5/` – Package entry point.
- `pyproject.toml` & `uv.lock` – Project metadata and locked dependencies (Python `>=3.11`).

## Setup & Usage

1. Install dependencies (using `uv` or `pip`):
   ```bash
   uv sync
   ```
   *(Ensure `pypdf`, `python-docx`, `pydantic`, `groq`, and `python-dotenv` are available in your environment.)*

2. Create a `.env` file in the project root with your Groq API key:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

3. Run the parser:
   ```bash
   uv run python resume_parser.py
   ```
