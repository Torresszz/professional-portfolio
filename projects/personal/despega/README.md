
<div align="center">

<img src="./assets/logo.png" alt="Despega Logo" width="220"/>

# Despega

### AI-Powered Job Interview Simulation & Career Preparation Platform

![Status](https://img.shields.io/badge/Status-Functional_Prototype-2EA44F?style=flat-square)
![Type](https://img.shields.io/badge/Project-Collaborative-2563EB?style=flat-square)
![Year](https://img.shields.io/badge/Year-2026-64748B?style=flat-square)
![Category](https://img.shields.io/badge/Category-Artificial_Intelligence-7C3AED?style=flat-square)
![TRL](https://img.shields.io/badge/Technology_Readiness-TRL_4-0891B2?style=flat-square)
![Deployment](https://img.shields.io/badge/Deployment-Local-64748B?style=flat-square)

**English** | [Español](./README.es.md)

[Back to Portfolio](../../../README.md)

</div>

---

## Project Overview

Despega is an AI-powered web platform designed to simulate job interviews and help candidates improve their professional communication and interview performance.

The platform integrates generative artificial intelligence, contextual interview simulation, voice interaction, automated answer evaluation and personalized feedback.

Despega was developed in December 2026 as an academic project for the Artificial Intelligence course at Instituto Tecnológico de Colima (TecNM).

The project was developed collaboratively, with individual responsibility for the complete software implementation.

## Project Information

| Field | Details |
| :--- | :--- |
| Project type | Collaborative academic project |
| Software development | Individual |
| Category | Artificial Intelligence / CareerTech |
| Development period | December 2026 |
| Institution | Instituto Tecnológico de Colima (TecNM) |
| Academic course | Artificial Intelligence |
| Primary role | Full Stack & AI Integration Developer |
| Development status | Functional prototype |
| Technology readiness | TRL 4 — Team assessment |
| Platform | Web application |
| Deployment status | Local environment |
| Development methodology | Design Thinking and incremental development |
| AI provider | Google Gemini API |
| Database | SQLite |

## Problem & Proposed Solution

Job seekers frequently face difficulties during recruitment processes due to limited interview experience, nervousness and insufficient feedback from employers.

Traditional interview preparation methods may require assistance from other people or access to specialized coaching services.

Despega addresses these challenges through an interactive simulation platform that generates personalized interview questions, evaluates candidate responses and provides structured recommendations.

The platform allows candidates to practice repeatedly, adapt interviews to specific job opportunities and monitor their progress over time.

## My Role & Responsibilities

**Ramón Torres Barajas — Full Stack & AI Integration Developer**

I was responsible for the complete software development of Despega, including system architecture, frontend development, backend development, artificial intelligence integration, database implementation and functional testing.

### Individual Technical Contributions

| Area | Contributions |
| :--- | :--- |
| Software Architecture | Design and implementation of a three-layer client-server architecture. |
| Frontend Development | Development of the complete web interface using React and Vite. |
| Backend Development | Design and implementation of the REST API using Python and FastAPI. |
| AI Integration | Integration of Google Gemini for interview simulation and automated evaluation. |
| Prompt Engineering | Design of instructions defining interviewer behavior, conversation rules and evaluation criteria. |
| Context Management | Integration of candidate profiles, resumes, job descriptions and conversation history into AI requests. |
| Structured Outputs | Processing and validation of AI-generated JSON responses. |
| Voice Interaction | Implementation of speech recognition and speech synthesis through the Web Speech API. |
| Document Processing | Implementation of PDF resume text extraction using pypdf. |
| Database | Design and implementation of interview and response persistence using SQLite and SQLAlchemy. |
| Data Visualization | Development of score indicators, feedback reports and historical progress charts. |
| Gamification | Implementation of animated launch and interview progress components. |
| API Optimization | Consolidation of answer evaluation and subsequent question generation into a single AI request. |
| System Integration | Integration of frontend, backend, database and external AI services. |
| Testing | Functional testing, troubleshooting and compatibility adjustments. |
| Version Control | Source code management using Git and GitHub. |

All software components were developed individually. Brand identity and business planning were completed by other team members, credited in the Development & Project Credits section.

## Main Features

### AI-Powered Virtual Interviewer

- Personalized interview question generation.
- Configurable job position and experience level.
- General, behavioral and technical interview categories.
- Configurable sessions containing 3 to 12 questions.
- Context-aware follow-up questions.
- Conversation history preservation.

### Voice-Based Interview Practice

- Automatic question reading through speech synthesis.
- Speech-to-text transcription of candidate responses.
- Mexican Spanish voice interaction.
- Editable response transcription before submission.
- Traditional text-based interaction.

### Automated Answer Evaluation

Each candidate response is evaluated using three criteria:

| Criterion | Description | Score |
| :--- | :--- | :---: |
| Clarity | How clearly the candidate communicates an idea. | 1–10 |
| Structure | Logical organization and development of the response. | 1–10 |
| Relevance | Alignment with the interview question and job requirements. | 1–10 |

The platform also provides an individual feedback comment for each answer.

### Personalized Feedback Reports

At the end of each interview, the platform generates:

- Overall performance score from 0 to 100.
- Interview performance summary.
- Three identified strengths.
- Three areas for improvement.
- Three actionable recommendations.
- An improved example of the weakest response.
- Individual question evaluation details.

### Resume & Job Description Adaptation

- PDF resume upload with a maximum size of 5 MB.
- Automatic extraction of resume text.
- Editable extracted information.
- Optional job vacancy description.
- Interview customization based on candidate experience and job requirements.

### Progress Tracking

- Completed interview history.
- Average performance score.
- Comparison between the first and latest completed interview.
- Historical performance charts.
- Evaluation averages by criterion.
- Access to previous interview reports.

### Gamified Interview Experience

- Animated interview launch sequence.
- Rocket-based interview progress indicator.
- Visual representation of interview completion.
- Brand-aligned interactive components.

## Application Screenshots

The following screenshots showcase the main interfaces
and functional capabilities of the Despega prototype,
captured during its local development and testing phase.

### Getting Started & Interview Configuration

| Home Page | Interview Configuration |
| :---: | :---: |
| <img src="./assets/screenshots/01-home.png" alt="Home Page" width="450"/> | <img src="./assets/screenshots/02-interview-setup.png" alt="Interview Configuration" width="450"/> |

### AI Interview Simulation & Feedback

| AI-Powered Interview | Personalized Feedback Report |
| :---: | :---: |
| <img src="./assets/screenshots/03-interview-simulation.png" alt="AI Interview Simulation" width="450"/> | <img src="./assets/screenshots/04-feedback-report.png" alt="Feedback Report" width="450"/> |

### Answer Evaluation & Progress Tracking

| Detailed Answer Evaluation | Progress Dashboard |
| :---: | :---: |
| <img src="./assets/screenshots/05-answer-evaluation.png" alt="Answer Evaluation" width="450"/> | <img src="./assets/screenshots/06-progress-dashboard.png" alt="Progress Dashboard" width="450"/> |

All screenshots correspond to the functional prototype
executed in a local development environment.

## Artificial Intelligence Techniques

| Technique | Application |
| :--- | :--- |
| Large Language Models (LLM) | Generation of interview questions, answer evaluations and feedback reports. |
| Prompt Engineering | Definition of interviewer behavior and evaluation instructions. |
| Contextual Personalization | Integration of resume information, job descriptions and candidate profiles. |
| Conversational Memory | Preservation of conversation context across interview turns. |
| Rubric-Based Evaluation | Automated scoring using predefined evaluation criteria. |
| Structured Outputs | JSON-based responses for application processing and visualization. |
| Speech-to-Text | Transcription of spoken candidate responses. |
| Text-to-Speech | Automatic reading of interview questions. |
| Document Processing | Extraction and preparation of resume information. |
| API Request Optimization | Combined answer evaluation and subsequent question generation. |

Despega integrates an existing generative language model rather than training a proprietary AI model.

Its evaluation system is designed for interview preparation and does not constitute a validated employment selection or recruitment assessment tool.

## Technical Stack

### Frontend

![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_5-646CFF?style=flat-square&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router_6-CA4245?style=flat-square&logo=reactrouter&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![SVG](https://img.shields.io/badge/SVG-FFB13B?style=flat-square&logo=svg&logoColor=black)
![Web Speech API](https://img.shields.io/badge/Web_Speech_API-2563EB?style=flat-square)

### Backend

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Uvicorn](https://img.shields.io/badge/Uvicorn-475569?style=flat-square)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![pypdf](https://img.shields.io/badge/pypdf-3776AB?style=flat-square)
![python-dotenv](https://img.shields.io/badge/python--dotenv-64748B?style=flat-square)

### Artificial Intelligence

![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Google AI Studio](https://img.shields.io/badge/Google_AI_Studio-4285F4?style=flat-square)
![Google GenAI SDK](https://img.shields.io/badge/Google_GenAI_SDK-4285F4?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-7C3AED?style=flat-square)

### Database & Persistence

![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2.0-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)

### Development Tools

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## System Architecture

Despega follows a three-layer client-server architecture that separates the presentation layer, application logic, external artificial intelligence services and data persistence.

```mermaid
flowchart TD
    USER[Candidate]

    FRONTEND["Web Frontend - React and Vite"]

    SPEECH["Web Speech API"]
    VISUAL["SVG and CSS Components"]

    BACKEND["REST API - FastAPI and Python"]

    PROMPTS["Interview Logic and Prompt Engineering"]
    PDF["PDF Processing - pypdf"]
    VALIDATION["Data Validation - Pydantic"]

    AI["Google Gemini API"]
    ORM["SQLAlchemy"]
    DB[(SQLite Database)]

    USER --> FRONTEND

    FRONTEND --> SPEECH
    FRONTEND --> VISUAL
    FRONTEND <-->|HTTP and JSON| BACKEND

    BACKEND --> PROMPTS
    BACKEND --> PDF
    BACKEND --> VALIDATION

    PROMPTS <--> AI
    BACKEND --> ORM
    ORM <--> DB
```

## Application Workflow

1. The candidate configures the job position, experience level, interview category and number of questions.
2. A resume and job description can optionally be provided.
3. The backend prepares contextual instructions for the AI model.
4. Gemini generates the initial interview question.
5. The candidate responds using text or voice.
6. Gemini evaluates the response and generates the next question.
7. Evaluation results and conversation turns are stored in the database.
8. The process continues until the configured number of questions is completed.
9. Gemini generates a personalized final feedback report.
10. The completed interview is added to the progress history.

```mermaid
flowchart TD
    START[Interview Configuration]
    CONTEXT[Candidate Context and Resume]
    QUESTION[AI-Generated Question]
    ANSWER[Candidate Response]
    EVALUATION[AI Evaluation]
    SAVE[Save Interview Turn]
    CHECK{Interview Complete?}
    NEXT[Next Question]
    REPORT[Final Feedback Report]
    PROGRESS[Progress Dashboard]

    START --> CONTEXT
    CONTEXT --> QUESTION
    QUESTION --> ANSWER
    ANSWER --> EVALUATION
    EVALUATION --> SAVE
    SAVE --> CHECK
    CHECK -->|No| NEXT
    NEXT --> QUESTION
    CHECK -->|Yes| REPORT
    REPORT --> PROGRESS
```

## Data Model

The application uses a relational data model based on interviews and their corresponding conversation turns.

```mermaid
erDiagram
    INTERVIEW ||--o{ INTERVIEW_TURN : contains

    INTERVIEW {
        int id PK
        string position
        string experience_level
        string interview_type
        text resume_text
        text job_description
        int question_count
        string status
        int overall_score
        json report
        datetime created_at
    }

    INTERVIEW_TURN {
        int id PK
        int interview_id FK
        int question_number
        text question
        text answer
        int clarity_score
        int structure_score
        int relevance_score
        text feedback
    }
```

This diagram represents the conceptual data structure described in the academic documentation.

## Testing & Validation

The functional prototype was tested locally on two Windows computers using Google Chrome and Microsoft Edge.

### Functional Test Results

| ID | Test | Result |
| :--- | :--- | :---: |
| PF-01 | Navigation between application interfaces | Passed |
| PF-02 | Interview configuration and initialization | Passed |
| PF-03 | PDF resume upload and text extraction | Passed |
| PF-04 | Question reading through speech synthesis | Passed |
| PF-05 | Voice response transcription | Passed |
| PF-06 | Automated answer evaluation | Passed |
| PF-07 | Context-aware follow-up questions | Passed |
| PF-08 | Rocket-based progress visualization | Passed |
| PF-09 | Final feedback report generation | Passed |
| PF-10 | Multiple interview sessions and progress tracking | Passed |
| PF-11 | Installation on a second computer | Passed |

**Functional test result: 11 out of 11 documented test cases passed.**

### AI Evaluation Example

A simulated six-question interview for a junior web developer position produced the following results:

| Evaluation Metric | Result |
| :--- | :---: |
| Overall score | 58/100 |
| Clarity | 6.0/10 |
| Structure | 5.0/10 |
| Relevance | 6.2/10 |

The generated feedback was reviewed by the development team for consistency with the candidate's responses, contextual follow-up questions and individual scores.

These results demonstrate the behavior of the prototype in a controlled test environment. They do not represent independent validation of AI evaluation accuracy or real-world recruitment outcomes.

## Technical Challenges & Solutions

| Challenge | Implemented Solution |
| :--- | :--- |
| AI API access restrictions | Configuration of an eligible Google AI project and API credentials. |
| AI request limits | Configurable model selection and combined evaluation/question generation. |
| Windows compatibility | Dependency version adjustments for SQLAlchemy. |
| API credential protection | Environment variable configuration, `.gitignore` exclusions and `.env.example` template. |
| Conversational consistency | Inclusion of previous interview turns in AI requests. |
| AI response processing | Structured JSON output and backend data validation. |

## Technology Readiness Level

The development team assessed Despega at Technology Readiness Level 4 (TRL 4).

The assessment was based on:

- Identification and integration of the main software components.
- Successful execution of the complete interview workflow.
- Functional testing in a controlled local environment.
- Validation on two computers.
- Identification of limitations affecting future scalability.

This classification represents the team's academic assessment, not an external certification.

## Development & Project Credits

| Contributor | Responsibility |
| :--- | :--- |
| **Ramón Torres Barajas** | Complete software development, architecture, frontend, backend, AI integration, database and system integration. |
| Gabriela Huezo Vargas | Logo design, visual identity and brand development. |
| Liliana Vargas Higareda | Business plan development. |

## Execution Environment

Despega currently operates in a local development environment.

| Component | Technology | Environment |
| :--- | :--- | :--- |
| Web frontend | React and Vite | Local — Port 5173 |
| Backend REST API | Python and FastAPI | Local — Port 8000 |
| Database | SQLite | Local persistence |
| Artificial intelligence | Google Gemini API | External cloud service |
| Voice interaction | Web Speech API | Browser-based |

**Deployment status:** Local functional prototype — Not publicly deployed.

The application has not undergone testing in a publicly deployed environment.

## Current Limitations & Future Development

The current prototype has the following limitations:

- No individual user accounts or authentication.
- Interview history is shared within the local installation.
- Dependency on external AI provider availability and usage limits.
- Limited browser compatibility for voice recognition.
- No camera-based nonverbal communication analysis.
- No public production deployment.

Potential future improvements include:

- User authentication and individual interview histories.
- Cloud deployment.
- Validation with external job seekers.
- Additional browser compatibility.
- Enhanced voice interaction.
- Nonverbal communication analysis.
- Improvements in AI evaluation reliability.

## Source Code

The project source code is maintained in the following GitHub repository:

| Repository | Description |
| :--- | :--- |
| [Despega](https://github.com/Torresszz/Despega) | Complete web frontend, Python backend and artificial intelligence integration. |

Repository access is managed by the project owner.

## GitHub Contribution Evidence

The complete software implementation of Despega was developed
individually by Ramón Torres Barajas.

The following evidence documents the initial source code
commit to the project's GitHub repository on December 11, 2026.

<details>
<summary><strong>View GitHub contribution evidence</strong></summary>

<br>

<p align="center">
  <img src="./assets/contributions/01-commit-history.png" alt="Despega GitHub Commit History" width="900"/>
</p>

</details>

## Academic Participation

Despega was developed as part of the Artificial Intelligence course within the Computer Systems Engineering program at Instituto Tecnológico de Colima (TecNM).

The final academic documentation was dated December 13, 2026.

The following document contains selected excerpts from the original academic project report, including the institutional cover page, system architecture, functional testing results, technology readiness assessment and project conclusions.

- [View academic project participation evidence (PDF)](./assets/documentation/despega-project-participation.pdf)

The complete academic documentation remains unpublished in this portfolio to protect the intellectual property of the project team.

## Project Documentation & Evidence

This portfolio entry documents the system architecture, implemented functionality, artificial intelligence techniques, functional testing and individual technical contributions associated with Despega.

### Available Evidence

- Official Despega logo and visual identity.
- [Application screenshots](#application-screenshots).
- [GitHub contribution evidence](#github-contribution-evidence).
- [Academic participation documentation](#academic-participation).
- [Functional testing results](#testing--validation).
- System architecture and application workflow diagrams.
- Conceptual database model.
- Source code repository.

## Intellectual Property

Despega was developed as a collaborative academic project with independently assigned responsibilities.

This portfolio entry documents my individual software engineering contributions while acknowledging the original authorship of the project's visual identity and business plan.

API credentials, confidential information and sensitive candidate data are not reproduced in this portfolio.

---

<div align="center">

**Despega · 2026**

Documented by Ramón Torres Barajas

[Professional Portfolio](../../../README.md)

</div>
