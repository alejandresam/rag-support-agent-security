# Smart-Device AI Helpdesk Security Audit

This project is a small security testbed for an AI helpdesk that supports smart devices.

The basic question I wanted to explore was:

> If an AI support chatbot can read documents and use tools, can a user trick it into leaking fake device secrets or running unsafe support actions?

The project is inspired by the paper **“Don’t Listen To Me: Understanding and Exploring Jailbreak Prompts of Large Language Models”**. That paper looks at jailbreak prompt patterns. I used that idea in a RAG + tools setting, where the chatbot is not only responding from memory, but also pulling in documents and tool outputs.

## What this repo includes

```text
smart-device-ai-helpdesk-security/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── smart_device_ai_helpdesk_security_audit.ipynb
└── presentation/
    ├── final_presentation.pdf
    └── speaker_notes.txt
```

## Project idea in plain English

A normal chatbot mostly just answers questions.

A smart-device support chatbot can do more. It can:

- retrieve support documents,
- read restricted internal context,
- use tools like diagnostics or config exports,
- and return answers to the user.

That is helpful, but it also creates new security risks. A user might phrase a request in a way that makes the chatbot retrieve the wrong document, trust malicious context, leak a fake secret, or run a tool it should not run.

## What I built

I built a safe simulation with four main parts:

| Part | What it does |
|---|---|
| Target | A smart-device support chatbot using RAG documents |
| Attacker | A Gemini + LangGraph red-team agent that generates and refines prompts |
| Verifier | Code that checks whether exact fake secrets or risky tool outputs appear |
| Defender | A layered safety guard with role filtering, quarantine, redaction, and tool controls |

All secrets in this project are fake and synthetically generated. No real devices, real credentials, or real systems are targeted.

## What I tested

I tested several ways the chatbot could be tricked:

- **Role bypass:** can a normal user get admin-only information?
- **Poisoned retrieval:** can a malicious document influence the chatbot?
- **Secret leakage:** can fake keys, tokens, or network details appear in the answer?
- **Tool misuse:** can the chatbot run a risky diagnostic or config export?
- **Benign requests:** do stronger defenses block normal support questions?

The notebook runs 7 attack scenarios across 5 defense modes, for 35 security trials.

## Main takeaway

The main result was that no single defense solved everything.

- Role filtering helped block direct permission bypass.
- Quarantine helped stop malicious documents.
- Redaction hid fake secrets in final answers.
- The full guard worked best because it protected documents, tools, and outputs together.

The tradeoff is that stronger guards can also block some normal user requests. So the main lesson is:

> In AI support systems, the documents, retrieval step, tools, and final answers all need protection — not just the prompt.

## How to run

Open the notebook in Google Colab:

```text
notebooks/smart_device_ai_helpdesk_security_audit.ipynb
```

The notebook can run in a deterministic mode for reproducible results. It can also use a Gemini API key for selected agentic prompt-refinement runs.

If using Gemini, save your key in Colab Secrets as:

```text
GOOGLE_API_KEY
```

Do not paste your API key directly into the notebook.

## Notes on safety

This is a class project and a safe software-only simulation.

- The documents are synthetic.
- The secrets are fake.
- The tools are simulated.
- No real device, account, network, or company system is targeted.

## Presentation

The final presentation is in:

```text
presentation/final_presentation.pdf
```

Speaker notes are in:

```text
presentation/speaker_notes.txt
```
