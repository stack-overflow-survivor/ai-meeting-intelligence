---
title: AI Meeting Intelligence Agent
emoji: 🧠
colorFrom: purple
colorTo: indigo
sdk: gradio
sdk_version: 5.9.1
app_file: app.py
pinned: false
license: mit
short_description: AI meeting transcription action items and summaries
python_version: "3.10"
---

# AI Meeting Intelligence Agent

Gradio and n8n agent turning meeting transcripts into action items decisions summaries and follow up emails.

**Status:** Working prototype | **Stack:** Python, Gradio, n8n | **Run:** `python app.py`

[What It Does](#what-it-does) · [Quickstart](#quickstart) · [Project Structure](#project-structure)

## What It Does

* **Extraction:** Sends a meeting transcript to GPT 4o mini and returns structured JSON with action items, decisions, a summary, and meeting sentiment.
* **Action items:** Captures a task, an owner, a due date, and a priority for each extracted item.
* **Follow up email:** Drafts a subject line and email body that are ready to review and send.
* **Workflow routing:** Describes an n8n workflow that takes Zoom recording events, fetches the transcript, creates Asana tasks per action item, and sends a summary email through Gmail.

The Gradio app includes a demo tab that works without an API key. Live analysis needs an OpenAI API key entered in the app or set in the environment, and the n8n path needs its own Zoom, Asana, Gmail, and OpenAI credentials configured in n8n.

## Quickstart

```bash
pip install -r requirements.txt
python app.py
```

Open the local address printed at startup. Paste a transcript in the analysis tab, or use the demo tab to see sample output first.

## Project Structure

```text
app.py            Gradio interface and meeting analysis logic
requirements.txt  Python dependencies
README.md         Setup and workflow notes
```

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
