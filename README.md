# Hey, I'm S.Sai Deepthi

```
 Final-Year B.Tech · AI & Machine Learning · Hyderabad, India
```

> I'm passionate about building AI-powered solutions that solve real-world problems —
> from intelligent agents to data-driven insights. Currently in my final year, I'm
> turning curiosity into code.

🔹 Published researcher &nbsp;·&nbsp; 🔹 LLM & GenAI Enthusiast &nbsp;·&nbsp; 🔹 Open to AI/ML & Data Roles

---

## About Me

- **B.Tech (AI & ML)** — Final Year
- Currently training in **Python Full Stack with AI** at **10000 Coders**
- Published **[MoodChef](https://www.ijprems.com/research-paper/moodchefmood-based-smart-recipe--recommender-with-cooking-assistance)** — AI-powered mood-based recipe recommendation system in **IJPREMS (2025)**
- Completed **AI Annotation Specialist Internship @ Tao Digitals** *(via Student Tribe, Hyderabad, Jun – Jul 2026)* — reviewing, categorizing, labeling and validating data against quality standards
- **Ex-AI Intern @ SmaranAI** — Built LLM-powered educational pipelines, prompt workflows, image annotation & AI content at scale
- Built **AI Course Generator For Topic**, a full-stack GenAI app that generates personalized courses from any topic, and runs on Mistral, Groq, Gemini or a local Ollama model
- Built and deployed **AI Medical Report Assistant**, a report-grounded assistant with OCR, an LLM explanation layer, a chatbot, report comparison and PDF export
- Built **SecureBank**, a full-stack digital banking system with role-based customer and admin portals, using **Bolt AI**, React, TypeScript and Supabase
- Currently deep-diving into **Multi-Agent Systems**
- Looking for roles in **AI Engineering · GenAI · Data Analytics · Prompt Engineering · Python Developer**

---

## Tech Arsenal

**Languages & Dev**
`Python` `SQL` `TypeScript` `JavaScript` `JSON` `Git` `GitHub`

**AI / ML / GenAI**
`Machine Learning` `Generative AI` `RAG` `Prompt Engineering` `LLM Applications` `Model Evaluation`

**Full Stack & Backend**
`FastAPI` `React` `Tailwind CSS` `Supabase` `PostgreSQL` `SQLAlchemy` `REST APIs` `JWT Auth`

**Data Analytics**
`Pandas` `NumPy` `EDA` `Data Cleaning` `Data Visualization`

**Tools & Platforms**
`Streamlit` `ChromaDB` `Groq` `Ollama` `Mistral` `Bolt AI` `Jupyter Notebook` `Google Colab` `VS Code` `ChatGPT API` `Gemini` `Claude`

---

## Featured Projects

### SecureBank — Banking Management System

A full-stack online banking simulation with separate customer and admin portals. Customers can register, manage accounts, transfer money to saved beneficiaries, deposit, withdraw, view statements and track spending. Admins monitor customers and transactions and manage account status. Built with **Bolt AI** and then reviewed and refined by me. It is an educational simulation and never moves real money.

- **Customer portal:** dashboard with spending, income vs expense and balance-trend charts, transaction history with search, filters, sorting, pagination and CSV export, account statements, beneficiary management, real-time notifications, and dark/light mode
- **Admin portal:** dashboard with volume metrics, customer management (activate / freeze / close accounts), transaction monitoring with suspicious-pattern flags, audited reversals, and downloadable reports
- **Safe money movement:** deposits, withdrawals and transfers run as server-side PostgreSQL functions with row locking (`FOR UPDATE`), so balances are validated on the server and transfers are atomic
- **Secure by design:** Row Level Security on every table, bcrypt-hashed passwords via Supabase Auth, role-based routing re-checked in the database, and an append-only `audit_logs` table
- **Database:** 6 related tables with foreign keys, indexes and `numeric(14,2)` money columns, plus Edge Functions for seeding and beneficiary account lookup

`React` `TypeScript` `Tailwind CSS` `Supabase` `PostgreSQL` `Recharts` `Vite`

→ [GitHub Repo](https://github.com/SaiDeepthi-22/Banking-Management-System)

### AI Course Generator For Topic

A full-stack GenAI web app that turns any topic into a personalized course. Learners pick a topic, difficulty level and available time, and the app generates a syllabus, lessons with real-world and code examples, quizzes and assignments, plus a context-aware AI tutor and progress tracking.

- **Provider-agnostic LLM layer:** one OpenAI-compatible client works with Mistral, Groq, Gemini, OpenAI or a fully local **Ollama** model, switched by editing three `.env` lines
- **Lazy generation:** the outline appears instantly, and each lesson is generated only when opened
- **Self-healing JSON pipeline:** retries and asks the model to repair malformed output
- **Adaptive regeneration:** weak modules are rewritten using the learner's quiz score
- **FastAPI** backend with JWT auth, SQLite and 7 SQLAlchemy tables; **React + Tailwind** frontend

`Python` `FastAPI` `Tailwind CSS` `SQLAlchemy` `Ollama` `Prompt Engineering` `LLM Applications`

→ [GitHub Repo](https://github.com/SaiDeepthi-22/ai-course-generator)

### AI Medical Report Assistant

A deployed Streamlit app that helps people understand their lab reports. Users upload a PDF, image or text report; the app extracts each test value, unit and reference range, flags values as Low / Normal / High using the report's own ranges, and explains the results in plain language. It never diagnoses or advises on medication.

- **OCR + parsing:** pdfplumber and Tesseract feed a rule-based parser for test names, values, units and ranges
- **Extracted facts vs AI text:** AI-generated explanations are clearly labelled and kept separate from the extracted values
- **Report-grounded chatbot:** TF-IDF retrieval over the uploaded report with safety rules; says when information is not in the report
- **Provider-agnostic LLM layer:** Gemini API or local Ollama, with retry and model fallback, plus an offline mode
- **Compare, dashboard and PDF export:** compare two reports, track values over time, and download a summary with a medical disclaimer
- **Secure by design:** salted PBKDF2 password hashing, per-user data isolation, automated test suite

`Python` `Streamlit` `Gemini API` `Ollama` `Tesseract OCR` `RAG` `SQLite` `scikit-learn`

→ [Live Demo](https://ai-medical-report-assistant-omrv.onrender.com/) &nbsp;|&nbsp; [GitHub Repo](https://github.com/SaiDeepthi-22/AI-medical-report-assistant)

### MoodChef — Mood-Based Smart Recipe Recommender With Cooking Assistance*

An intelligent platform that maps user mood to personalised recipe suggestions. Built recommendation logic integrating mood classification with a curated recipe database.\
**Published as a research paper in IJPREMS (2025).** Extension **MoodChef+** (SHAP/LIME explainability) accepted at **IDEA 2026**.

`Python` `AI/ML` `Recommendation Logic` `SQLite`

→ [Live Demo](https://moodchef-mood-basedsmart-recipe.onrender.com) &nbsp;|&nbsp; [View Paper](https://www.ijprems.com/research-paper/moodchefmood-based-smart-recipe--recommender-with-cooking-assistance) &nbsp;|&nbsp; [GitHub Repo](https://github.com/SaiDeepthi-22/MoodChef)

### AI-Based Medical Report Analyzer

The first version of the medical report project: a Streamlit app that analyzes clinical lab reports and highlights abnormal parameters. It was later rebuilt into the AI Medical Report Assistant above.

`Python` `Streamlit` `Pandas` `NumPy` `Matplotlib` `pdfplumber` `pytesseract`

→ [GitHub Repo](https://github.com/SaiDeepthi-22/AI-Medical-Report-Analyzer)

---

## Experience

**AI Annotation Specialist Intern @ Tao Digitals** *(via Student Tribe, Hyderabad · Jun – Jul 2026)*

- Reviewed, categorized, labeled and validated data against project quality standards

**AI Intern @ SmaranAI** *(Jan – Apr 2026, Remote)*

- Designed prompt workflows using ChatGPT & Gemini to auto-generate CBSE-style questions across subjects and difficulty levels
- Performed image annotation and AI data labeling
- Structured Python for Data Science module content
- Formatted and validated JSON content for platform deployment

---

## Current Focus

```
🔹 Python Full Stack with AI (10000 Coders)
🔹 Building AI Agents with LangGraph
🔹 Exploring RAG & LLM Workflows
🔹 Prompt Engineering for Production
🔹 Data Analytics & Business Intelligence
```

---

## Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/samatham-sai-deepthi/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](https://mail.google.com/mail/?view=cm&to=samathamsaideepthi@gmail.com)

📍 Hyderabad, India

---

*"Learning, building, and improving — every single day."*
