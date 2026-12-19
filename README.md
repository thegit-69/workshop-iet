# AI Career Prep Agent

Give the app your resume and a company. It researches the company, checks your resume
against the skills it finds, and creates a match score with evidence, a 7-day preparation
plan, likely interview questions, and a recruiter message.

**Built with:** LangGraph · LangChain · Groq · Tavily · ChromaDB · Streamlit

## How it works

```mermaid
flowchart LR
    A[Resume PDF + company + role] --> B[1 · Reader<br/>pypdf + Groq]
    B --> C[2 · Researcher<br/>Tavily + Groq]
    C -->|fewer than 5 skills: search wider| C
    C --> D[3 · Matcher<br/>ChromaDB + Groq]
    D --> E[4 · Planner<br/>Groq]
    E --> F[Report: score, plan, questions, message]
```

1. **Reader** extracts the resume text and identifies the applicant's name and skills.
2. **Researcher** searches for company and role requirements, with a wider search if it
   finds too few skills.
3. **Matcher** compares the resume with each researched skill and scores the evidence.
4. **Planner** creates a preparation plan, interview questions, and a recruiter message.

The uploaded resume is processed in memory and is not saved by the app.

## Run locally

Requirements: Python 3.12 and API keys from [Groq](https://console.groq.com) and
[Tavily](https://tavily.com).

```powershell
git clone https://github.com/<YOUR-USERNAME>/<REPOSITORY>.git
cd <REPOSITORY>
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Open `.env` and replace the example values with your own `GROQ_API_KEY` and
`TAVILY_API_KEY`. Keep `.env` private; it is ignored by Git. Then start the app:

```powershell
python -m streamlit run app.py
```

On macOS or Linux, activate the environment with `source .venv/bin/activate` and copy
the template with `cp .env.example .env`.

## Push to GitHub

1. Create an empty repository on GitHub. Do not initialize it with a README, license, or
   `.gitignore` because those files are already in this project.
2. From the project folder, check that your local secrets file is ignored:

   ```powershell
   git check-ignore -v .env
   git status --short
   ```

3. Stage the project and inspect the staged filenames before committing. Confirm that
   `.env` and `.streamlit/secrets.toml` are not listed:

   ```powershell
   git add .
   git diff --cached --name-only
   git commit -m "Prepare career prep agent for deployment"
   ```

4. Add the URL of the empty GitHub repository and push the `main` branch:

   ```powershell
   git remote add origin https://github.com/<YOUR-USERNAME>/<REPOSITORY>.git
   git push -u origin main
   ```

If a real API key was ever committed or shared, revoke it and create a replacement. Removing
the file in a later commit does not remove a secret from Git history.

## Deploy on Streamlit Community Cloud

1. Push the project to GitHub using the steps above.
2. Sign in at [share.streamlit.io](https://share.streamlit.io) with GitHub and authorize
   access to the repository.
3. Choose **Create app**, select this repository and the `main` branch, and set the
   **Main file path** to `app.py`. Choose Python 3.12 if prompted.
4. Open the app's **Settings → Secrets** and add your values in TOML format:

   ```toml
   MY_NAME = "Your Name"
   GROQ_API_KEY = "your-groq-api-key"
   GROQ_MODEL = "openai/gpt-oss-120b"
   TAVILY_API_KEY = "your-tavily-api-key"
   ```

5. Save the secrets and deploy. Streamlit Cloud installs packages from
   `requirements.txt`; the app reads these settings from Streamlit Secrets, so do not
   upload `.env` or paste keys into source files.

Future pushes to the selected branch will update the deployed app. If deployment logs
report an unsupported SQLite version, see the note near the top of `app.py` for the
project-specific ChromaDB workaround.
