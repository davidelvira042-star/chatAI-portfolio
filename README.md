# chatAI — AI Appointment Booking System

Production-deployed bilingual conversational AI platform for appointment scheduling.

🔗 **Live demo:** [mychatai.online](https://mychatai.online)

---

## Overview

chatAI is a production-grade full-stack AI application that handles appointment booking through natural conversation in Romanian and Russian. The system processes free-form user input through a two-stage AI pipeline, extracts structured appointment data, validates it against business rules, and persists confirmed bookings to a PostgreSQL database — all without any manual intervention.

The architecture was designed with separation of concerns between language understanding and language generation, allowing independent tuning of each layer without affecting the other.

---

## System Architecture

### Dual NLU / NLG Pipeline

**Stage 1 — NLU (GPT-4.1, T=0.0)**
User sends free-form message → GPT-4.1 extracts structured fields (date, time, service, contact, language) via constrained prompting → output is deterministic and repeatable

**Stage 2 — Pydantic Validation**
Extracted fields are validated against a strict schema → type checking + business rules enforcement → validation failure triggers a targeted correction prompt, not a conversation restart

**Stage 3 — FSM Conversation Controller**
Deterministic state machine tracks which fields are collected and which are missing → decides next dialogue action → LLM handles language, FSM handles logic

**Stage 4 — NLG (GPT-4.1, T=0.7)**
FSM state passed to NLG layer → generates natural, contextual response in the user's detected language

**Stage 5 — PostgreSQL Write**
Only fully validated appointment data is written → SQLAlchemy ORM → UUID v4 primary keys → psycopg2 driver

> **Why two separate AI calls?** The NLU call runs at T=0.0 for deterministic extraction. The NLG call runs at T=0.7 for natural responses. A single call would force a temperature compromise that degrades both tasks.

**Why two separate AI calls instead of one?**
The NLU call runs at temperature 0.0 for deterministic, repeatable extraction. The NLG call runs at temperature 0.7 for natural, varied responses. Merging them into one call would force a temperature compromise that degrades both tasks.

---

## Tech Stack

| Layer | Technology | Details |
|-------|-----------|---------|
| Backend | FastAPI (Python 3.11) | Async request handling, dependency injection |
| AI — NLU | OpenAI GPT-4.1 API | T=0.0, structured extraction, direct API calls |
| AI — NLG | OpenAI GPT-4.1 API | T=0.7, contextual response generation |
| Conversation Control | Custom FSM | Multi-turn state tracking per session |
| Data Validation | Pydantic v2 | Schema enforcement before any DB write |
| ORM | SQLAlchemy | Declarative models, relationship mapping |
| Database | PostgreSQL | psycopg2 driver, UUID v4 primary keys |
| Authentication | JWT (python-jose) | Token-based auth, bcrypt password hashing |
| Task Scheduling | APScheduler | Automated appointment reminders |
| Frontend | React | Bilingual UI (RO/RU), dark mode |
| Middleware | CORS | Configured for production domain |
| Deployment | VPS | Live at mychatai.online |

---

## Key Technical Decisions

**No wrapper libraries for OpenAI**
The OpenAI API is called directly via the `openai` Python SDK with explicit parameter control — no LangChain, no abstraction layers. This gives full control over temperature, system prompts, token limits, and response parsing.

**Prompt-enforced JSON output from NLU**
The NLU system prompt instructs GPT-4.1 to return only raw JSON matching a defined schema. The response is stripped of any markdown formatting before being passed to `json.loads()` and then validated against a Pydantic model. Validation failures trigger a targeted correction prompt rather than a full conversation restart.

**FSM for conversation state**
Rather than relying on the LLM to track conversation state implicitly (unreliable), a deterministic FSM controls which fields have been collected, which are missing, and what the next prompt should ask. The LLM handles language; the FSM handles logic.

**UUID v4 primary keys**
All entities use UUID v4 instead of sequential integers to prevent enumeration attacks and support future distributed deployment.

---

## Features

- Bilingual conversation (Romanian / Russian) with automatic language detection
- Multi-turn dialogue with persistent state across conversation turns
- Structured data extraction from completely free-form natural language
- Pydantic schema validation before any database write
- JWT authentication with bcrypt password hashing
- Automated appointment reminders via APScheduler
- Admin dashboard with full appointment CRUD
- Dark mode UI
- Production deployment on live domain

---

## Database Schema (simplified)

```sql
users         — id (UUID), email, hashed_password, role, created_at
appointments  — id (UUID), user_id (FK), service, date, time, 
                contact_info, status, language, created_at
conversations — id (UUID), user_id (FK), state, collected_fields, 
                updated_at
```

---

## Source Code

Source code is private. Live demo available at [mychatai.online](https://mychatai.online).

For code review as part of a hiring process, please contact via [Upwork](https://upwork.com).
