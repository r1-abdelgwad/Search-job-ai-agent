# Search Job AI Agent

### AI-Powered Multi-Agent Job Search & Matching System

An intelligent job search and matching system built with **CrewAI**. It uses a team of specialized AI agents to discover job opportunities, extract job information from web pages, and evaluate how well each opportunity matches a candidate's skills and career preferences.

Instead of manually searching through multiple job platforms, this system automates the process and generates a personalized job matching report.

---

## Key Features

- **Automated Job Search:** Generate relevant job search queries based on the candidate's profile.
- **Multi-Platform Discovery:** Search for opportunities across LinkedIn, Wuzzuf, Indeed, and supported web sources.
- **Web Scraping & Information Extraction:** Extract job details such as company, location, salary, description, and required skills.
- **AI-Powered Job Matching:** Compare job requirements with the candidate's technical skills and preferences.
- **Job Ranking:** Calculate matching scores and rank opportunities from highest to lowest relevance.
- **Personalized Reports:** Generate a structured Markdown report containing job details, matching skills, missing skills, and application links.

---

## System Architecture

```mermaid
flowchart TD
    A["User Candidate Profile"] --> B["Agent 1: Search Query Generator"]
    B --> C["Agent 2: Job Search Agent"]
    C --> D["Agent 3: Web Scraping Agent"]
    D --> E["Agent 4: Job Matching Agent"]
    E --> F["Personalized Job Matching Report"]
```

### Agent 1: Job Search Query Generator

Generates relevant and diverse search queries based on the candidate's profile.

**Inputs:**

- Target job title
- Technical skills
- Experience level
- Preferred location
- Job type
- Preferred job platforms
- Country

**Output:** A structured list of **3** job search queries (`SuggestedSearchQueries` with `min_length=3, max_length=3`).

> **Note (LLM Rate Limit):** Agent 1 is intentionally configured to generate a small number of queries (**3 queries**) due to **LLM rate and token limits** (e.g., Groq free-tier TPM/RPM limits). Generating fewer queries keeps downstream search, scraping, and matching calls within quota. You can increase `min_length` / `max_length` in `SuggestedSearchQueries` and update `search_queries_recommendation_task` if you are using a higher-quota LLM.

### Agent 2: Job Search Agent

Uses the Tavily Search API to discover relevant job opportunities.

**Responsibilities:**

- Search using the generated queries.
- Discover job postings from supported platforms (`linkedin.com`, `wuzzuf.net`, `indeed.com`).
- Collect job titles and original URLs.
- Remove duplicate results.
- Filter out irrelevant pages when possible.

**Output:** A structured collection of job titles and URLs.

### Agent 3: Web Scraping Agent

Uses ScrapeGraphAI to extract information from discovered job pages.

**Extracted Information:**

- Job title
- Company name
- Location
- Salary
- Job description
- Required skills
- Experience level
- Employment type
- Application URL
- Original source URL

**Output:** Structured job information.

### Agent 4: Job Matching & Career Report Specialist

Evaluates the extracted job opportunities against the candidate's profile.

**Responsibilities:**

- Compare technical skills and job requirements.
- Evaluate experience level, location, and employment preferences.
- Calculate a matching score (0–100).
- Identify matching and missing skills.
- Filter out jobs with a score below 40.
- Rank matching jobs from highest to lowest score.
- Generate a detailed Markdown report.

**Output:** A personalized Job Matching Report.

---

## Tech Stack

| Technology    | Purpose                                |
| ------------- | -------------------------------------- |
| Python        | Main programming language              |
| CrewAI        | Multi-agent orchestration              |
| Groq          | LLM inference                          |
| `openai/gpt-oss-20b` | Language model (via Groq)       |
| Tavily        | Web search and job discovery           |
| ScrapeGraphAI | AI-powered web scraping                |
| Pydantic      | Data validation and structured outputs |
| Google Colab  | Development and execution environment  |

---

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/r1-abdelgwad/Search-job-ai-agent.git
cd Search-job-ai-agent
```

### 2. Install Dependencies

Run the following commands in your Google Colab notebook:

```python
!pip install -U "crewai[tools]"
!pip install -U tavily-python scrapegraph-py
!pip install -U litellm
```

### 3. Configure API Keys

The project requires API keys for the following services:

- **Groq API:** For language model inference.
- **Tavily API:** For web search.
- **ScrapeGraphAI API:** For web scraping and information extraction.

In Google Colab, add these keys under **Secrets**:

```text
GROQ_API_KEY
TAVILY_API_KEY
SCRAPEGRAPH_API_KEY
```

Enable notebook access for each secret.

### 4. Run the Notebook

Open [`Search_job_AI_Agent.ipynb`](Search_job_AI_Agent.ipynb) in Google Colab, configure your API keys, and execute the cells in order.

---

## Example User Profile

The system accepts a candidate profile containing:

```python
user_skills = {
    "Job_Title": "Junior AI Engineer",
    "Technical_Skills": [
        "Python",
        "RAG",
        "NLP",
        "Agents"
    ],
    "Experience_Level": "Junior",
    "Preferred_Location": "Egypt",
    "Job_Type": "Remote",
    "platforms": [
        "LinkedIn",
        "Wuzzuf",
        "Indeed"
    ],
    "country": "Egypt"
}
```

The system uses this information to generate relevant queries and evaluate discovered opportunities.

---

## Generated Outputs

The system saves its results in the `ai-agent-outputs/` directory.

| File                                   | Description                        |
| -------------------------------------- | ---------------------------------- |
| `step_1_suggested_search_queries.json` | Generated job search queries       |
| `step_2_search_results.json`           | Discovered job postings            |
| `step_3_search_results.json`           | Extracted job information          |
| `step_4_job_matching_report.md`        | Final personalized matching report |

---

## Job Matching Report

The final report includes:

- Candidate profile summary
- Ranked matching opportunities
- Company and job details
- Required skills
- Matching skills
- Missing skills
- Matching score
- Explanation of the match
- Application and original source links
- Final recommendations and summary

---

## Future Improvements

- Add more job platforms and company career pages.
- Improve job description extraction and data cleaning.
- Add advanced semantic matching using embeddings.
- Introduce personalized skill-gap analysis.
- Generate downloadable PDF reports.
- Add a Streamlit dashboard for an interactive user experience.
- Support multiple candidate profiles and continuous job monitoring.
