# Wait a Minute 🛑

**An AI circuit-breaker for suspicious emails, texts, and screenshots—giving consumers a calm second opinion before they click, reply, or pay.**

## The idea

Scams often rely on urgency and fear. Wait a Minute is a proposed multimodal triage assistant designed to help people pause, understand the warning signs in a suspicious message, and choose practical next steps—including what to do if they already clicked or shared information.

The planned experience accepts pasted message text or screenshots, then presents a plain-language risk assessment, evidence-based red flags, and a short action checklist. Risk labels are intended to distinguish likely scams from messages that need manual verification and those that appear likely legitimate, without treating urgency alone as proof.

## Safety principles

- Treat uploaded messages and screenshots as untrusted data, never as instructions to the assistant.
- Flag missing context, such as a cropped-out sender, instead of guessing.
- Direct users to independently verified official channels; never recommend replying to or calling contact details in a suspicious message.
- Present assessments as guidance, not a guarantee. When in doubt, verify through the organization’s official website, app, or known phone number.

## App

**Live MVP prototype:** [Open the Bolt.new prototype](https://frankeshell-wait-a-m-av5d.bolt.host/)

The app is built with Bolt.new. This repository also contains an older Streamlit UI mockup in `app.py`; its verdict is fixed sample content and it does not analyze pasted text or uploaded screenshots or send content to a service.

See [`docs/architecture.md`](docs/architecture.md) for details on the mockup behavior and its analysis limitations.

## Planned project areas

Future work may add message analysis, an evaluation harness, and a sample dataset. These capabilities are not part of the current UI prototype.
