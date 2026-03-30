# Mercedes-Benz VoiceBot

> Enterprise AI Voice Agent for Automated Workshop Appointment Booking

![Status](https://img.shields.io/badge/Status-Production-success)
![Platform](https://img.shields.io/badge/Platform-Enterprise-blue)
![AI](https://img.shields.io/badge/AI-Voice%20Agent-purple)

## Overview

AI-powered voice agent deployed across the Mercedes-Benz retail network for automated workshop appointment scheduling. Handles thousands of calls monthly with natural language understanding and seamless integration into existing telephony infrastructure.

![VoiceBot Demo](screenshots/demo.gif)

## The Challenge

Mercedes-Benz dealerships receive high volumes of service appointment calls. Manual handling leads to:
- Long wait times for customers
- Inconsistent service quality
- High operational costs
- Limited availability outside business hours

## The Solution

An intelligent voice agent that:
- Understands natural language requests in German
- Handles multi-turn conversations with context retention
- Integrates with Dealer Management Systems (DMS)
- Operates 24/7 without human intervention

## Key Features

| Feature | Description |
|---------|-------------|
| **Natural Language Understanding** | Processes free-form speech, not just keywords |
| **Multi-Turn Dialogues** | Maintains context across conversation turns |
| **DMS Integration** | Real-time availability checks and booking |
| **Fallback Handling** | Seamless handoff to human agents when needed |
| **Analytics Dashboard** | Real-time monitoring and success metrics |

## Architecture

![Architecture](assets/architecture.png)

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Telephony     │────▶│   Voice Agent   │────▶│      DMS        │
│   Gateway       │     │   (Google ADK)  │     │   Integration   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                               │
                               ▼
                        ┌─────────────────┐
                        │   Analytics &   │
                        │   Monitoring    │
                        └─────────────────┘
```

## Tech Stack

- **Voice Recognition:** Google ADK (Agent Development Kit)
- **NLU Engine:** Custom intent classification
- **Telephony:** SIP/ISDN Gateway Integration
- **Backend:** Python, FastAPI
- **Infrastructure:** Azure Cloud
- **Monitoring:** Custom Analytics Dashboard

## Results

| Metric | Value |
|--------|-------|
| **Booking Success Rate** | 99.2% |
| **Average Call Duration** | 2:34 min |
| **Customer Satisfaction** | 4.6/5.0 |
| **Cost Reduction** | ~40% vs. manual |
| **Availability** | 24/7 |

## Screenshots

<p align="center">
  <img src="screenshots/dashboard.png" width="400" alt="Analytics Dashboard">
  <img src="screenshots/conversation.png" width="400" alt="Conversation Flow">
</p>

<p align="center">
  <img src="screenshots/booking.png" width="400" alt="Booking Confirmation">
  <img src="screenshots/analytics.png" width="400" alt="Performance Analytics">
</p>

## Demo

> **Note:** This is an enterprise project. Source code is proprietary.

A redacted demo video showcasing the conversation flow is available upon request.

## Contact

**Philipp Dangelmaier**
AI Engineer & Consultant

- Website: [the1ne.de](https://the1ne.de)
- Email: backoffice@the1ne.de
- LinkedIn: [philipp-dangelmaier](https://linkedin.com/in/philipp-dangelmaier)

---

*This repository serves as a portfolio showcase. The actual implementation is proprietary to Mercedes-Benz AG.*
