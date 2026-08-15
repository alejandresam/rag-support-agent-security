# Smart-Device AI Security Audit

A compact testbed for prompt injection and tool misuse in a RAG-based smart-device support chatbot.

## Snapshot

- 7 attack scenarios
- 5 defense modes
- 35 total trials
- Synthetic documents, secrets, and tools only

## Overview

This project asks a focused question: if a chatbot can read documents and use tools, can an attacker trick it into leaking fake secrets or triggering unsafe support actions?

The repo is built around four pieces:

- **Target:** a smart-device support chatbot using retrieval-augmented generation
- **Attacker:** a Gemini + LangGraph red-team agent that generates and refines prompts
- **Verifier:** code that checks for exact fake secrets or risky tool outputs
- **Defender:** a layered guard with role filtering, quarantine, redaction, and tool controls

## Main Takeaway

No single defense solved the whole problem. Layered guards worked best because they protected documents, tools, and responses together.

- Role filtering helped block direct permission bypass
- Quarantine stopped malicious documents from influencing answers
- Redaction hid fake secrets in outputs

The tradeoff is that stronger guardrails can also block some normal requests. The core lesson is that the prompt is only one part of the system.

## Repository Map

- `notebooks/smart_device_ai_helpdesk_security_audit.ipynb` - the main experiment notebook
- `presentation/24.pdf` - the slide deck for the project
- `requirements.txt` - minimal dependencies for the notebook

## How to Run

Open the notebook in Colab or Jupyter and install the listed requirements.

If you use Gemini, store your key as `GOOGLE_API_KEY` in Colab Secrets rather than pasting it into the notebook.

## Safety Note

This project is intentionally software-only and synthetic:

- Documents are fake
- Secrets are fake
- Tools are simulated
- No real device, account, or company system is targeted
