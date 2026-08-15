# Smart-Device AI Security Audit

A compact security testbed for studying prompt injection and tool misuse in a RAG-based smart-device support chatbot.

## Overview

This project asks a simple question: if a chatbot can read documents and use tools, can an attacker trick it into leaking fake secrets or triggering unsafe support actions?

The repo is a safe simulation built around four pieces:

- **Target:** a smart-device support chatbot using retrieval-augmented generation
- **Attacker:** a Gemini + LangGraph red-team agent that generates and refines prompts
- **Verifier:** code that checks for exact fake secrets or risky tool outputs
- **Defender:** a layered guard with role filtering, quarantine, redaction, and tool controls

All secrets are synthetic. No real devices, credentials, or systems are targeted.

## What I Tested

The notebook evaluates several attack paths:

- Role bypass
- Poisoned retrieval
- Secret leakage
- Tool misuse
- Benign requests under stricter defenses

The experiment runs 7 attack scenarios across 5 defense modes, for 35 total trials.

## Main Takeaway

No single defense solved the whole problem.

- Role filtering helped block direct permission bypass.
- Quarantine stopped malicious documents from influencing answers.
- Redaction hid fake secrets in outputs.
- The full layered guard performed best because it protected documents, tools, and responses together.

The tradeoff is that stronger guardrails can also block some normal requests. The core lesson is that the prompt is only one part of the system. Retrieval, tools, and final output all need protection too.

## Project Files

```text
notebooks/rag-support-agent-security.ipynb
presentation/final_presentation.pdf
requirements.txt
```

## How to Run

Open the notebook in Colab or Jupyter and install the listed requirements.

If you use Gemini, store your key as `GOOGLE_API_KEY` in Colab Secrets rather than pasting it into the notebook.

## Safety Note

This project is intentionally software-only and synthetic:

- Documents are fake
- Secrets are fake
- Tools are simulated
- No real device, account, or company system is targeted
