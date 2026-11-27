# VIP – Virtual Interview Patient

> A patient who is always ready to talk.

**VIP** is a voice-first virtual patient for medical students to practise history-taking. A student talks to it in English, out loud, at 11 pm, as often as they like, with no actor to book and no one watching. The patient has a believable medical background, a distinct personality, and reveals the real story **only when the student asks the right questions**.

Built at **HackaTUM 2026** for the **Avelios** challenge *"VIP – Virtual Interview Patient"*.

---

## Why

Simulated-patient actors are the bottleneck in medical training: many students, few trained actors, a handful of 20-minute slots. Every slot counts, so students arrive nervous. VIP gives every student a patient for on-demand practice.

## What it does

```
Student:  What brings you in today?
Patient:  Honestly, it's probably nothing. My wife made me come.
Student:  What does "nothing" feel like?
Patient:  A tightness in my chest. Mostly on the stairs at the depot.
Student:  Do you smoke?
Patient:  Twenty a day, for thirty years. I'm very good at it.
```

- **Live voice conversation**: speech in, speech out, low latency, handles interruptions and pauses
- **Selective disclosure**: facts come out only when asked, in lay language ("my chest feels tight", not "angina")
- **Consistent story**: the patient's facts are fixed up front and never contradicted, even 15 minutes in
- **Distinct personalities**: the same case played by different personas feels like two different people
- **Feedback coach**: after the talk, shows what the student covered, what they missed, and how they communicated
- **Evaluation harness**: automated runs that measure the patient's behaviour across many conversations, not just one lucky demo

## Architecture

```
┌──────────────┐  WebRTC audio   ┌──────────────────────┐
│   Browser    │◄───────────────►│ OpenAI Realtime API  │
│  (web/)      │                 │ speech ↔ speech      │
└──────┬───────┘                 └──────────────────────┘
       │ transcript + ephemeral token
┌──────▼───────┐
│   Server     │── Disclosure ledger (async supervisor model)
│  (server/)   │── Feedback coach / history extraction
└──────┬───────┘
       │ loads
┌──────▼───────┐
│ cases/       │  case file (facts) + persona cards (personality)
└──────────────┘
```

| Component | Role |
|---|---|
| **Voice layer** | OpenAI Realtime API over WebRTC, directly from the browser. Built-in voice activity detection for turn-taking and barge-in. Per-turn latency is shown in the UI. |
| **Patient engine** | System prompt built from a case file and a persona card, with layered disclosure rules. |
| **Supervisor** | An async text model reads the live transcript and keeps a ledger of which facts have been revealed. It flags contradictions and invented facts. |
| **Feedback coach** | Compares the ledger against a history-taking checklist (SOCRATES, medication, allergies, family and social history, ICE) and rates communication (open questions, empathy, jargon). |
| **Eval harness** | Simulated students (thorough, lazy, adversarial) run text-mode interviews. An LLM judge scores each transcript. |

## Case files

Medical facts and personality are kept separate, so **one case can be played by several personas**.

**Case** (`cases/angina_case.json`): what is medically true.

```json
{
  "id": "stable-angina-01",
  "chief_complaint": "Chest tightness on exertion since Tuesday",
  "facts": [
    {
      "topic": "smoking",
      "truth": "20 cigarettes/day for 30 years",
      "first_answer": "Now and then.",
      "on_follow_up": "Alright... twenty a day. For thirty years.",
      "trigger": "asks about smoking, tobacco or habits"
    },
    {
      "topic": "medication",
      "truth": "Ramipril 5 mg for blood pressure, often forgotten",
      "first_answer": "Nothing special.",
      "on_follow_up": "Oh, the blood pressure pills. When I remember them.",
      "trigger": "asks about medication, tablets or prescriptions"
    }
  ]
}
```

**Persona** (`cases/personas/truck_driver.json`): how the patient talks.

```json
{
  "name": "Frank Weber",
  "age": 58,
  "occupation": "Truck driver",
  "style": "Dry humour, downplays everything, short answers",
  "emotion_baseline": "Calm on the surface, quietly worried",
  "hidden_concern": "Losing his driving licence and his job",
  "voice": "Low, gruff, slightly amused"
}
```

## Getting started

> 🚧 Work in progress: the commands below describe the planned setup.

**Requirements:** Node.js 20+, an OpenAI API key with Realtime access, and a headset microphone (recommended).

```bash
git clone https://github.com/zuoaooo/vip-patient.git
cd vip-patient
cp .env.example .env          # add OPENAI_API_KEY
npm install
npm run dev                   # starts web/ and server/
```

Open `http://localhost:5173`, pick a case and a persona, allow microphone access and start talking. If the room is too loud, use **push-to-talk** or the **text input** fallback.

### Run the evaluation harness

```bash
npm run eval -- --case stable-angina-01 --persona truck_driver --runs 20
```

It writes a report with:

| Metric | Meaning |
|---|---|
| Unprompted disclosures | Facts revealed without being asked |
| Contradictions | Statements that conflict with the case file |
| Invented facts | Symptoms or history not in the case file |
| Jargon rate | Medical terms the patient should not use |
| Character breaks | Admits being an AI, gives a diagnosis, etc. |
| Latency p50 / p95 | End-to-end turn latency (voice mode) |

## Project structure

```
vip-patient/
├── web/        # Frontend: voice UI, transcript, latency, feedback page
├── server/     # Ephemeral tokens, transcripts, supervisor, feedback coach
├── cases/      # Case files and persona cards
│   └── personas/
├── eval/       # Simulated students, LLM judge, reports
└── README.md
```

## Roadmap

- [x] Concept and case schema
- [ ] Voice conversation with one case and two personas
- [ ] Layered disclosure and the supervisor ledger
- [ ] Evaluation harness and metrics report
- [ ] Feedback coach and structured history extraction
- [ ] Case creator: generate a case from a one-line description
- [ ] Lightweight 2D avatar driven by audio level and emotion

### Out of scope

Login, user management, coverage of every medical speciality, and video avatars. The focus is a patient that *feels real*.

## Team

Built at HackaTUM 2026. Team members to be added.

## Acknowledgements

Challenge by [Avelios](https://www.avelios.com), with thanks to their medically informed mentors on site.
