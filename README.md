# NeuralHire AI

**Intelligent Resume Screening & Candidate Matching Pipeline**

An end-to-end automated recruitment system built with n8n, OpenAI GPT-4o, Gmail API, Google Drive, and Airtable. The pipeline processes incoming resumes via email, analyzes them with AI, matches candidates to open positions, generates tailored interview questions, and schedules interviews — all without manual intervention.

---

## Architecture

```
Email Received → Attachment Extraction → Text Parsing → Validation
    → Duplicate Detection → Cloud Storage → AI Resume Analysis
    → Job Matching → Candidate Scoring → Interview Questions
    → Confirmation Email → Response Evaluation → Interview Scheduling
```

The system consists of **two n8n workflows** that work together:

- **Workflow 1 — Resume Processing**: Handles incoming resumes, AI analysis, job matching, and sends interview questions to qualified candidates
- **Workflow 2 — Interview Evaluation**: Processes candidate responses, scores answers with AI, updates records, and schedules interviews for top candidates

---

## Features

- **Automated Email Monitoring** — Gmail trigger polls for new emails with resume attachments
- **Multi-Format Support** — Processes PDF resumes directly; images go through OCR
- **Duplicate Detection** — Prevents reprocessing using fingerprint-based deduplication via Airtable
- **AI Resume Analysis** — GPT-4o extracts skills, experience, education, and generates structured candidate profiles
- **Smart Job Matching** — Matches candidates against active job openings with urgency-based prioritization
- **AI Scoring** — 0-100 score based on skills alignment (40%), experience relevance (30%), education fit (20%), and profile strength (10%)
- **Automated Interview Questions** — Second AI agent generates 5 tailored interview questions based on candidate profile and matched position
- **Response Evaluation** — AI evaluates candidate answers and assigns an interview score
- **Automated Scheduling** — Google Calendar integration creates interview events for qualified candidates
- **Comprehensive Logging** — Every outcome (success, error, duplicate, extraction failure) is logged to Airtable

---

## Tech Stack

| Technology | Role | Description |
|---|---|---|
| **n8n** | Orchestration | 36-node workflow automation engine |
| **OpenAI GPT-4o** | AI Intelligence | Resume analysis, question generation, response evaluation |
| **Gmail API** | Communication | Email triggers, confirmations, and interview invitations |
| **Airtable** | Data Layer | Candidate records, job openings, processing logs, deduplication |
| **Google Drive** | File Storage | Centralized resume repository |
| **Google Calendar** | Scheduling | Automated interview event creation |

---

## Workflow 1 — Resume Processing Pipeline

### Pipeline Stages (16 nodes)

| # | Stage | Description |
|---|---|---|
| 1 | Gmail Trigger | Detects new unread emails with attachments |
| 2 | Code Processor | Preprocesses email metadata |
| 3 | Attachment Check | Validates email contains files |
| 4 | File Type Router | Routes PDFs vs images for different processing |
| 5 | PDF Text Extraction | Parses resume text from PDF documents |
| 6 | Text Validation | Verifies extraction completeness |
| 7 | Dedupe Preparation | Generates unique content fingerprint |
| 8 | Duplicate Check | Queries Airtable for existing records |
| 9 | Google Drive Upload | Stores validated resume in cloud |
| 10 | AI Agent 1 — Resume Analyzer | GPT-4o extracts structured candidate profile |
| 11 | Job Matching | Matches candidate against open positions |
| 12 | Save to Airtable | Stores analysis results in Analyzed CVs table |
| 13 | AI Agent 2 — HR Questions | Generates 5 tailored interview questions |
| 14 | Send Confirmation Email | Sends questions to candidate via email |
| 15 | Write to Logs | Logs processing outcome to Airtable |
| 16 | Mark as Read | Marks original email as read in Gmail |

### Error Handling

- Dedicated error output routing on AI Agent nodes
- Separate log entries for: success, AI errors, extraction failures, duplicates, and missing attachments
- All errors are recorded in Airtable with timestamps and error messages

---

## Workflow 2 — Interview Evaluation Pipeline

### Pipeline Stages

| # | Stage | Description |
|---|---|---|
| 1 | Gmail Trigger | Detects candidate reply emails (`Re: Next Steps`) |
| 2 | Subject Validation | Confirms email is a response to interview questions |
| 3 | Candidate Lookup | Searches Airtable for candidate record by email |
| 4 | AI Evaluation | GPT-4o scores candidate responses (0-100) |
| 5 | Score Parsing | Extracts structured score and evaluation summary |
| 6 | Record Update | Updates Airtable with interview score and final score |
| 7 | Result Check | Routes based on pass/fail threshold |
| 8 | Result Email (Pass) | Sends interview invitation to qualified candidates |
| 9 | Result Email (Fail) | Sends professional rejection to unqualified candidates |
| 10 | Calendar Event | Schedules Google Calendar interview for passing candidates |
| 11 | Mark as Read | Marks response email as read |

---

## AI Scoring System

### Resume Score (Workflow 1)
- Skills Alignment: 40%
- Experience Relevance: 30%
- Education Fit: 20%
- Overall Profile Strength: 10%

### Interview Score (Workflow 2)
- AI evaluates depth and quality of candidate responses
- Generates evaluation summary with strengths and areas of concern

### Final Score
- Weighted combination of resume and interview scores
- Candidates above threshold are automatically scheduled for interviews

---

## Data Model (Airtable)

### Analyzed CVs Table
| Field | Type | Description |
|---|---|---|
| Candidate Name | Text | Full name extracted from resume |
| Email | Email | Candidate contact email |
| Phone Number | Phone | Extracted phone number |
| Experience | Text | Years of experience |
| Habilities | Text | Skills extracted from resume |
| Location | Text | Candidate location |
| Suggested Position | Text | AI-matched job position |
| Score | Number | Resume analysis score (0-100) |
| Interview Score | Number | Response evaluation score (0-100) |
| Final Score | Number | Weighted combined score |
| Summary | Long Text | AI-generated candidate summary |
| Status | Status | Processing status |
| File Link | URL | Google Drive link to resume |
| Related Job Opening | Link | Linked record to Job Openings table |

### AI Logs Table
| Field | Type | Description |
|---|---|---|
| File Name | Text | Processed file name |
| Candidate Name | Text | Extracted candidate name |
| Status File | Status | Success / Error / Duplicate |
| File Link | URL | Google Drive link |
| Error Message | Text | Error details if applicable |
| Date | Date | Processing timestamp |

---

## Setup & Configuration

### Prerequisites
- n8n instance (self-hosted or cloud)
- OpenAI API key with GPT-4o access
- Gmail account with API access enabled
- Google Drive access
- Google Calendar access
- Airtable account with base configured

### Installation

1. Import `Workflow_1_Resume_Processing.json` into n8n
2. Import `Workflow_2_Interview_Evaluation.json` into n8n
3. Configure credentials for each service (Gmail, OpenAI, Airtable, Google Drive, Google Calendar)
4. Create Airtable base with the tables described in the Data Model section
5. Activate both workflows

---

## Project Structure

```
neuralhire-ai/
├── README.md
├── workflows/
│   ├── Workflow_1_Resume_Processing.json
│   └── Workflow_2_Interview_Evaluation.json
├── docs/
│   ├── architecture-diagram.png
│   └── workflow-screenshots/
│       ├── workflow-1-overview.png
│       └── workflow-2-overview.png
├── presentation/
│   └── NeuralHire_AI_Presentation.pptx
└── sample-data/
    └── sample-resume.pdf
```

---

## Key Learnings

- Designed and implemented multi-agent AI systems for real-world automation
- Applied LLM-based structured data extraction from unstructured documents
- Built event-driven architectures using email triggers and webhook patterns
- Implemented deduplication strategies for data pipeline reliability
- Integrated multiple cloud services (Gmail, Drive, Calendar, Airtable) into a unified workflow
- Developed error handling patterns for production AI systems

---

## Course Information

- **Course**: ITAI 2277 — AI Applications
- **Project**: NeuralHire AI — Automated Recruitment Pipeline
- **Tools**: n8n, OpenAI GPT-4o, Gmail API, Google Drive, Airtable, Google Calendar

---

## License

This project was created as part of an academic course. All rights reserved.
