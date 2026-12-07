# JobGenie AI – Smart Job Recommendation System

JobGenie AI is a Flask-based web application that analyses a candidate's PDF resume and recommends relevant job roles using Natural Language Processing (NLP) and machine-learning similarity techniques. It also highlights relevant skills, helps users explore job listings, and provides rule-based career guidance through an integrated chatbot.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation and Setup](#installation-and-setup)
- [Running the Application](#running-the-application)
- [Application Routes](#application-routes)
- [Dataset](#dataset)
- [Machine Learning Approach](#machine-learning-approach)
- [Database](#database)
- [Current Scope and Limitations](#current-scope-and-limitations)
- [Security Notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [Future Improvements](#future-improvements)

## Overview

Finding suitable jobs can be difficult when a candidate is unsure how their skills and experience align with available roles. JobGenie AI aims to make this process easier by comparing resume content with job descriptions and required skills in its dataset.

The application extracts text from a PDF resume, processes the text, calculates similarity scores against job records, and returns the most relevant matches. It also surfaces matched and missing skills to help users understand potential areas for improvement.

> **Project scope:** The current version uses a local CSV job dataset and a TF-IDF/cosine-similarity recommendation approach. It is a resume-to-job matching application, not a live job marketplace or a supervised job-placement prediction system.

## Key Features

- **User authentication:** Sign-up, sign-in, sign-out, and authentication-status endpoints backed by SQLite.
- **PDF resume upload:** Accepts PDF resumes and extracts text using PyMuPDF.
- **Resume-to-job matching:** Compares resume text with job information using TF-IDF vectors and cosine similarity.
- **Top job recommendations:** Returns up to five relevant job recommendations.
- **Skill analysis:** Identifies skills found in the resume and skills associated with recommended roles.
- **Job search:** Searches the local job dataset and provides search suggestions.
- **Career chatbot:** Provides rule-based career guidance using the current recommendation context.
- **Visual analytics:** Displays job-match and skill-coverage charts in the frontend.
- **Responsive web interface:** HTML, CSS, and JavaScript frontend served by Flask.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, Flask |
| Machine Learning / NLP | Scikit-learn, TF-IDF, cosine similarity |
| PDF Processing | PyMuPDF |
| Data Handling | Pandas, NumPy |
| Database | SQLite |
| Charts | Chart.js |

## How It Works

1. A user opens JobGenie AI and can create an account or sign in.
2. The user uploads a text-based PDF resume.
3. The Flask backend validates the upload and extracts its text with PyMuPDF.
4. The recommendation engine preprocesses the resume text and compares it with job records from `dataset.csv`.
5. TF-IDF vectorization converts text into numerical features; cosine similarity calculates the match score.
6. The application returns relevant job roles and skill information to the frontend.
7. The frontend displays recommendations and visual analytics. The chatbot can provide rule-based guidance using available context.

## Project Structure

```text
AI-ML Project/
├── app.py                  # Flask application, routes, authentication and upload handling
├── model.py                # Resume/job preprocessing and recommendation engine
├── chatbot.py              # Rule-based career chatbot responses
├── dataset.csv             # Local job-role dataset
├── jobgenie.db             # SQLite authentication database (created/used at runtime)
├── requirements.txt        # Python dependencies
├── templates/
│   └── index.html          # Main web application page
├── static/
│   ├── css/
│   │   └── style.css       # Application styles
│   └── js/
│       └── main.js         # Frontend interactions and API calls
├── .gitignore
└── .vscode/
    └── settings.json       # Editor settings, if present
```

The archive may also contain local development folders such as `.venv`, `__pycache__`, and `.git`. These are not required to install or run the application on another computer.

## Requirements

- Python 3.10 or newer (Python 3.11 is a suitable choice)
- Visual Studio Code or another code editor
- `pip` (Python package installer)
- A modern web browser

The Python dependencies are listed in `requirements.txt`:

```text
Flask>=3.0,<4
PyMuPDF>=1.26,<2
pandas>=2.2,<3
scikit-learn>=1.5,<2
numpy>=1.26,<3
```

## Installation and Setup

### 1. Extract and open the project

Extract the ZIP archive, then open the extracted `AI-ML Project` folder in VS Code.

### 2. Create a virtual environment

Open the VS Code terminal in the project root and run:

**Windows PowerShell**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks activation for the current terminal session, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

**Windows Command Prompt**

```bat
python -m venv venv
venv\Scripts\activate.bat
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Start the application

```bash
python app.py
```

When the Flask development server starts, open:

```text
http://127.0.0.1:5000
```

or:

```text
http://localhost:5000
```

To stop the server, press `Ctrl + C` in the terminal.

## Running the Application

Keep the terminal running while using the website. The Flask server serves the frontend and handles its API requests.

Suggested smoke-test sequence:

1. Open the local URL.
2. Create an account and sign in.
3. Upload a text-based PDF resume.
4. Review the extracted resume information and job recommendations.
5. Check match scores and skill-gap information.
6. Try searching for a job title or skill.
7. Open the chatbot and ask a career-related question.
8. Sign out and verify the authentication state.

Scanned/image-only PDFs may not contain extractable text. For best results, use a text-based PDF.

## Application Routes

The current Flask application defines the following routes:

| Method | Route | Purpose |
|---|---|---|
| GET | `/` | Serves the main application page |
| GET | `/auth/status` | Returns the current authentication status |
| POST | `/signup` | Creates a user account |
| POST | `/signin` | Authenticates a user |
| POST | `/logout` | Ends the current session |
| POST | `/upload` | Accepts a PDF resume and extracts its text |
| POST | `/predict` | Generates job recommendations from resume text |
| GET | `/search` | Searches jobs in the local dataset |
| GET | `/search_suggestions` | Returns job-search suggestions |
| POST | `/chatbot` | Returns a career-chatbot response |

These are application endpoints, not a separately deployed public API. Request payloads and response formats should be checked in `app.py` and `static/js/main.js` when integrating another client.

## Dataset

The application uses `dataset.csv` as its local job dataset. The inspected file contains **148 records** and the following columns:

| Column | Description |
|---|---|
| `job_title` | Job role/title |
| `job_description` | Description of the role |
| `skills` | Skills associated with the role |
| `category` | Job category |
| `location` | Job location |

Recommendations and search results are limited to the records available in this CSV file. The current implementation does not fetch live vacancies from external job portals.

## Machine Learning Approach

The recommendation engine in `model.py` uses text similarity:

### 1. Text preprocessing

Resume and job text are cleaned and prepared before comparison. The project also includes skill extraction and parsing helpers.

### 2. TF-IDF vectorization

`TfidfVectorizer` converts text into numerical feature vectors. The current vectorizer uses unigram and bigram features (`ngram_range=(1, 2)`).

### 3. Cosine similarity

Cosine similarity compares the resume vector with job vectors and produces similarity scores. Roles with higher similarity are ranked as stronger text matches.

### 4. Recommendation output

The engine returns a ranked set of relevant roles (up to five by default), together with matching information used by the interface.

**Important:** A similarity score indicates textual similarity between the resume and a job record. It should not be interpreted as a probability of getting hired or as a guaranteed measure of candidate suitability.

## Database

The application uses SQLite for user authentication data. The database file is named `jobgenie.db` and is accessed by the Flask backend.

SQLite is suitable for local development and demonstration. If the application is later deployed for multiple users or production workloads, database configuration, migrations, backups, and access controls should be reviewed before moving to a managed database.

## Current Scope and Limitations

- Job information comes from a static local CSV dataset; live job listings are not integrated.
- Recommendation is based on TF-IDF and cosine similarity, not a supervised model trained on hiring outcomes.
- The chatbot is rule-based; it is not an LLM-powered conversational assistant.
- Resume extraction works best with text-based PDFs; scanned PDFs may require OCR, which is not included in the current dependency list.
- Match scores represent text similarity, not hiring probability.
- The project currently runs as a Flask development application and needs security and deployment hardening before public production use.

## Security Notes

Before deploying this application publicly:

- Set a strong, unique `JOBGENIE_SECRET_KEY` environment variable. Do not use the development fallback secret.
- Disable Flask debug mode in production and run behind a production WSGI server.
- Review authentication protections, session-cookie settings, password handling, and authorization checks for every sensitive endpoint.
- Add appropriate CSRF protection where required by the authentication/session design.
- Validate and safely handle uploaded files; retain file-size and file-type restrictions.
- Do not commit real user databases, credentials, secrets, or private resumes to Git.
- Use HTTPS and configure secure deployment settings.

The current code starts Flask with debug mode enabled for local development. Do not expose that development server directly to the public internet.

## Troubleshooting

### `python` is not recognized

Install Python, ensure it is added to PATH, restart the terminal, and verify:

```bash
python --version
```

### PowerShell cannot activate the virtual environment

Run the process-scoped execution-policy command shown in [Installation and Setup](#installation-and-setup), then activate the environment again.

### `ModuleNotFoundError`

Confirm that the virtual environment is active, then reinstall dependencies:

```bash
pip install -r requirements.txt
```

### Port 5000 is already in use

Stop the other process using port 5000, or update the port in the `app.run(...)` statement in `app.py` and open the corresponding local URL.

### Resume upload returns no useful text

Check that the file is a valid PDF and contains selectable text. Image-only/scanned PDFs need OCR support, which is not currently part of this project.

### Recommendations are empty or unexpected

Check that `dataset.csv` is present in the project root, has the expected columns, and contains usable job descriptions and skills. Also check the Flask terminal for errors.

## Future Improvements

Potential next steps for the project include:

- Add OCR support for scanned resumes.
- Integrate verified external job sources or a maintained job-listing API.
- Improve skill extraction with a curated skill taxonomy or NLP entity recognition.
- Add filters for location, category, experience level, and job type.
- Add saved jobs and recommendation history.
- Add automated tests for authentication, uploads, recommendations, and search.
- Improve accessibility and mobile usability.
- Add production configuration, structured logging, database migrations, and deployment documentation.
- Evaluate recommendation quality with a labelled test dataset and appropriate ranking metrics.

---

Updating the README and Pushing to GitHub
After editing or replacing this README.md in the project root, open the VS Code terminal in the repository folder and run:

git status
git add README.md
git commit -m "Update project README documentation"
git push origin main

These commands stage only README.md, create a commit, and push the commit to the main branch on the configured remote named origin.

If Git reports nothing to commit, there are no new README changes to commit. If git push is rejected because the remote contains newer commits, first review and pull the remote changes before trying again; do not force-push unless you intentionally understand and want to overwrite remote history.

## Author

**JobGenie AI – Smart Job Recommendation System**

Built as an AI/ML project using Python, Flask, NLP, and machine-learning-based text similarity.

