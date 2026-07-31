# AI Digital Twin

An interactive AI chatbot that represents **Saurabh Sawarkar** — answering questions about career, background, skills, and experience in a natural, professional conversation.

**Live demo:** [https://ai-digital-twin-bq66.onrender.com/](https://ai-digital-twin-bq66.onrender.com/)

---

## Overview

This project is a personal **digital twin**: a Gradio web app powered by OpenAI that lets visitors explore my professional profile through conversation instead of scrolling a static resume.

The twin is grounded in a LinkedIn profile export and a personal summary, stays on-topic for career-related questions, and can capture visitor interest or unanswered questions for follow-up.

## Features

- **Conversational profile** — Ask about background, experience, skills, and current work in plain language
- **Grounded responses** — Context built from `linkedin.pdf` and `summary.txt`, so answers reflect real profile data
- **Tool calling** — The model can:
  - Record visitor contact details when someone wants to get in touch
  - Log questions it cannot answer, so nothing is guessed or made up
- **Push notifications** — Contact requests and unknown questions are sent via [Pushover](https://pushover.net/) (optional)
- **Custom UI** — Dark-themed Gradio chat interface with example prompts to get started quickly

## How it works

```
Visitor → Gradio Chat UI → OpenAI (gpt-5.4-mini)
                              ↓
                    System prompt + LinkedIn context
                              ↓
                    Tool calls (optional)
                              ↓
                    Pushover notification / response
```

1. On startup, the app loads LinkedIn PDF text and a personal summary into a system prompt (`context.py`).
2. Each user message is sent to OpenAI with that context and a set of function tools (`tools.py`).
3. If the model needs to record a lead or an unknown question, it calls the appropriate tool, which triggers a Pushover notification.
4. The final reply is streamed back in the chat interface.

## Tech stack

| Layer | Technology |
|-------|------------|
| UI | [Gradio](https://gradio.app/) |
| LLM | [OpenAI API](https://platform.openai.com/) (`gpt-5.4-mini`) |
| PDF parsing | [pypdf](https://pypi.org/project/pypdf/) |
| Notifications | [Pushover API](https://pushover.net/api) |
| Local env | [uv](https://docs.astral.sh/uv/) |
| Deployment | [Render](https://render.com/) |

## Project structure

```
├── app.py           # Gradio chat app and OpenAI integration
├── context.py       # System prompt built from LinkedIn + summary
├── tools.py         # Function tools and Pushover notifications
├── styles.py        # Custom CSS, JS, and example prompts
├── linkedin.pdf     # LinkedIn profile export (context source)
├── summary.txt      # Personal summary (context source)
├── render.yaml      # Render deployment config
├── pyproject.toml   # uv / Python dependencies
└── requirements.txt # pip dependencies (Render build)
```

## Local setup

### Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/getting-started/installation/) (recommended)
- OpenAI API key

### 1. Clone and install

```bash
git clone https://github.com/SaurabhSawarkar/AI_DIGITAL_TWIN.git
cd AI_DIGITAL_TWIN

uv sync
```

### 2. Configure environment

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key

# Optional — enables contact / unknown-question notifications
PUSHOVER_USER=your_pushover_user_key
PUSHOVER_TOKEN=your_pushover_app_token
```

### 3. Customize context

- Replace `linkedin.pdf` with your own LinkedIn profile export
- Edit `summary.txt` with a short personal summary
- Adjust example prompts in `styles.py` if desired

### 4. Run locally

```bash
uv run app.py
```

Open the URL shown in the terminal (default: `http://127.0.0.1:7860`).

## Deployment (Render)

The app is configured for Render via `render.yaml`:

1. Create a new **Web Service** on [Render](https://render.com/) and connect this repository
2. Set the environment variable `OPENAI_API_KEY` in the Render dashboard
3. Optionally set `PUSHOVER_USER` and `PUSHOVER_TOKEN` for notifications
4. Deploy — Render runs `pip install -r requirements.txt` and starts with `python app.py`

The app listens on `0.0.0.0` and uses the `PORT` environment variable provided by Render.

## Example questions

Try asking:

- *"Tell me about your background and experience."*
- *"What kinds of projects are you working on now?"*
- *"What are your strongest technical skills?"*
- *"How can I get in touch with you?"*

## Author

**Saurabh Sawarkar**  
Software engineer and engineering manager based in Bangalore, originally from Nagpur, Maharashtra.

---

Built as a portfolio project to explore AI agents, tool calling, and interactive personal branding.
