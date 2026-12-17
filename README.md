# AI Job Application Assistant

Finds job posts, collects the contact emails published in them, and drafts a personal email for each one from your résumé. You read and edit every draft before it is sent.

**[Open the web version](https://job-search-mail-automation.vercel.app)**

## How it works

```mermaid
flowchart LR
    s["Search results from a SERP API"] --> e["Collect published emails"]
    e --> r["Read the résumé"]
    r --> d["Draft with an LLM on Groq"]
    d --> h["You review and edit"]
    h --> m["Send by SMTP"]
```

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py
```

Add your search and Groq keys in the sidebar. For Gmail, create an [app password](https://myaccount.google.com/apppasswords) and use that instead of your own.

## Files

- `app.py`: the Streamlit app
- `job_automation.py`: search, email extraction, drafting and sending

Write only to addresses that companies publish for applications, and keep the numbers small.
