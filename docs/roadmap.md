# Product Roadmap — Wait a Minute

## Current state

Wait a Minute is a proposed scam-triage experience; the repository currently contains a UI prototype with illustrative, fixed sample content. It does not analyze messages, connect to email or messaging accounts, or send alerts.

## Proposed future capabilities

### Email protection

- Explore an opt-in Gmail integration that can identify potentially scam-like email and surface a timely warning, reducing the need for users to manually evaluate every message.
- Define a privacy-first approach before implementation: request only the access needed, explain what message data is processed and where, and give users clear control over access and retention.
- Evaluate detection quality and false positives with representative legitimate and scam messages. Make uncertainty clear and provide a way to review or dismiss warnings; do not treat a warning as proof of fraud.

### iOS-first mobile app

- Explore an iOS app that can help users assess scam-like text messages and send mobile alerts when a message appears suspicious.
- Investigate feasible iOS integration and notification paths, including the platform permissions and restrictions that apply. Do not assume an app can silently read all messages; design around explicit user consent and available system capabilities.
- Keep message processing and data retention privacy-conscious, explain what users share, and test alerts for both missed scams and false positives.

These are roadmap ideas, not available features or confirmed technical commitments. Prioritize them after validating user needs, platform feasibility, privacy expectations, and detection quality.
