# Vocara: AI voice agents for small businesses

**A receptionist that answers every call, set up in minutes.** Vocara lets a business create an AI voice agent from a template (receptionist, customer support or sales), fill in its own details and talk to the agent live in the browser. After each call, Vocara writes it up: transcript, summary, the caller's details and what the agent did, such as booking an appointment.

[▶ Try the live demo (free account)](https://vocara.shabbir.pro) · [Deutsche Fassung](README.de.md)

[![Vocara landing page](screenshots/01-landing-light.png)](https://vocara.shabbir.pro)

> This repository is the case study: what the product does and how well it works. The application is not published; **a code walkthrough is available in interviews.** All businesses, callers and calls shown here are made up.

---

## The problem

Small businesses miss calls. The dentist is with a patient, the shop is busy, and the office closes at six. Every missed call can be a lost booking or an unhappy customer. A human receptionist for every hour of the day is too expensive, and old phone menus annoy callers.

An AI voice agent can pick up every call, answer common questions and book appointments. But it has to be easy to set up without technical skills, sound natural, never pretend to be human, and leave a clear record of every call.

## What a business can do

1. **Start from a template:** receptionist (bookings and messages), customer support (answers from the business's own documents) or sales (qualifies new leads).
2. **Teach it the business** with a simple form: name, opening hours, services, location. The agent's greeting is filled in from these details.
3. **Talk to it in the browser** with one click, and watch the live transcript.
4. **Read every call afterwards:** the full transcript, a short summary, the caller's name and number, the reason for the call, and the actions taken, such as an appointment booked.
5. **See how the agents are doing** on the overview: calls per day, outcomes, success rate and cost per minute.
6. **Bring its own AI keys** if it wants to pay providers directly. Keys are stored encrypted and never shown again.

| | |
|---|---|
| ![Agent editor with the test call panel](screenshots/02-agent-editor-light.png) | ![A call with summary, details and actions](screenshots/03-call-detail-light.png) |
| ![Overview of all agents' calls](screenshots/06-dashboard-light.png) | ![Call history](screenshots/07-calls-light.png) |

More screenshots, in light and dark and on a phone: [`screenshots/`](screenshots/).

## Results

| | Result |
|---|---|
| Set-up | a working receptionist from a template in a few minutes, without technical skills |
| Call records | every call is written up automatically, and each summary is checked against the call's recorded outcome |
| Resilience | if an AI provider is busy or down, the call moves to a backup provider instead of leaving the caller in silence |
| Honesty | the agent always introduces itself as an AI assistant, as the EU AI Act requires from August 2026 |
| Running cost | runs on free tiers with hard limits: 3-minute calls, daily limits per account and a switch that pauses calls |

## Safety and privacy

- **Each business's data is kept strictly separate.**
- **Own keys stay secret:** stored encrypted, used only on the server, never sent back to the browser.
- **Built for the EU:** data is hosted in the EU, and the agent is always transparent about being an AI.
- **Cost limits instead of a bill:** usage caps per account and for the whole platform, and an off switch.

## Tech (high level)

Next.js and TypeScript for the web app, Python for the voice agents, LiveKit for real-time voice, Supabase for accounts and data, speech and language models from Deepgram, Groq and Google; light and dark mode, works on phones.

## What we learned

- **Templates beat blank pages.** Small businesses don't want to write prompts. Starting from a receptionist that already knows how to book, they only fill in their details.
- **The call record is the product.** Owners trust the agent because they can read every call, see what it booked, and check the summary against what happened.
- **Plan for providers failing.** Real-time voice has no room for errors. A backup for every provider keeps the caller in a conversation.
- **Be honest by design.** Introducing itself as an AI assistant is a legal requirement, and customers see it as a reason to trust the product.

---

Built by [Shabbir](https://shabbir.pro). Code walkthrough available in interviews.
