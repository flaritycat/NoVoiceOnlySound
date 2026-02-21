# Sound-to-Intent Assistive Interface (Prototype Concept)

An assistive interface that maps a user’s **non-verbal vocalizations (“sounds”)** to **intents** (meanings) and then triggers **actions** (communication, control, safety).  
Instead of forcing speech-to-text to work on atypical speech, the system is **intent-first**: define meaning → teach the user’s sound → recognize sound → execute intent.

This repo documents the concept, capabilities, architecture, safety constraints, and a practical prototype roadmap.

---

## Problem Statement

Some users cannot produce understandable words, but **can produce consistent, distinguishable sounds** (or can produce repeatable physiological signals even when audio is unreliable). Conventional voice assistants assume intelligible speech. This project proposes a **personalized signal-to-intent layer** that can work with:

- non-speech vocalizations (hums, clicks, breaths, etc.)
- highly atypical speech that fails standard ASR
- optional sensor support (e.g., throat vibration, EMG) when audio alone is insufficient

---

## Core Idea

### Intent-first mapping
1. Define a small set of **intents** (meanings) like `HELP`, `YES`, `NO`, `WATER`, `TOILET`, `NEXT`, `SELECT`, `STOP`.
2. Present each intent as a **card** (image + optional action preview).
3. Record the user’s **sound** for that intent (multiple examples).
4. Train/configure a recognizer to map **sound → intent**.
5. At runtime: user makes a sound → system triggers the intent’s action.

The “language” belongs to the user.

---

## Capabilities

### Communication
- Convert intent to:
  - spoken phrase (TTS)
  - on-screen text
  - symbol display
- “Conversation scaffolding” via **contexts** (see below) even with few distinct sounds.

### Control & automation
- Local actions:
  - play alert tone
  - open a screen
  - call caregiver / send message (implementation-dependent)
- External actions:
  - smart home (Home Assistant / MQTT / HomeKit via Shortcuts)
  - trigger workflows on a server/assistant stack (e.g., OVOS)

### Safety behaviors
- High confidence threshold (“no action when unsure”)
- **Global STOP/HELP** always available
- Logging + correction to improve over time

---

## Context Modes (More Meaning From Fewer Sounds)

If the user can only produce a handful of distinct sounds, use **state/context** to multiplex meaning.

Examples:
- **Global context (always listening):** `HELP`, `STOP`
- **Confirmation context:** `YES`, `NO`
- **Menu context:** `NEXT`, `BACK`, `SELECT`
- **Task context:** “Choose drink” (NEXT cycles options, SELECT confirms)

Same sound can map differently depending on context. This is how reliable UIs work.

---

## System Architecture (High level)

### Enrollment (Teaching phase)
- Select intent card (image/action preview)
- Record **10–30 samples** per intent
- Automatic trimming and quality control:
  - VAD to segment
  - reject silence / clipping / too quiet
  - normalize audio levels
- Store labeled samples + metadata (timestamp, noise estimate)

### Runtime (Use phase)
- Capture audio (continuous or push-to-talk)
- Segment sound events (VAD)
- Transform audio → representation:
  - features (MFCC/spectrogram), or
  - embeddings (“audio fingerprints”)
- Classify sound → intent label
- Execute action if confidence ≥ threshold

### Recognition strategies
- **Embedding + nearest-neighbor** (simple, robust for small intent sets)
- **Embedding + lightweight classifier** (logistic regression / small NN)
- Exportable on-device formats:
  - **TFLite** (Android)
  - **Core ML** (iOS)

---

## Hardware Options

### Tier 1: Audio-only (fastest)
- Phone mic / USB mic
- Works best in controlled noise conditions

### Tier 2: Noise-resistant audio
- Better mic or **contact/throat mic** (less room noise impact)

### Tier 3: Multi-sensor (highest reliability for hard cases)
When sound is inconsistent or environments are noisy:
- throat vibration sensors
- accelerometer patches
- EMG (muscle activity)
- fuse signals with audio for better classification

---

## Platform Options

### Phone-first app (recommended end-state)
- On-device enrollment + recognition + actions
- Optional network bridge to external systems

### OVOS integration (assistant ecosystem)
OVOS can be used as an action/integration layer (skills, smart home, etc.).  
Your recognizer can behave like:
- a custom “STT” that returns **tokens** (intent IDs), not words
- or a sidecar service that publishes intent events on a message bus

### Siri / Apple ecosystem
- Siri cannot be trained to recognize custom non-speech sounds directly.
- Your app **can** expose actions to Siri/Shortcuts via **App Intents** (launch listening mode, run actions, automation glue).  
Siri becomes a launcher/automation endpoint, not the recognizer.

---

## Reliability Rules (Non-negotiable in assistive UX)

- **Confidence gating:** no action unless confident
- **Priority intents:** HELP/STOP get extra samples + stricter handling
- **Context narrowing:** limit valid intents in each mode
- **Audit trail:** log detections, confidence, context, action outcome
- **Retraining loop:** caregiver can correct misfires and add samples

---

## Constraints / Non-goals

- Not aimed at open-ended conversational transcription.
- Best for finite intent sets (typical: 8–50, sometimes 100+ with context modes).
- Requires per-user enrollment data.
- Needs explicit safety design to avoid accidental triggers.

---

## Prototype Roadmap

### Phase 1: MVP (1–2 weeks)
- 8–12 intents: HELP, STOP, YES, NO, NEXT, BACK, SELECT, WATER, TOILET
- Intent deck UI + recording wizard
- Audio-only recognizer (embedding + nearest neighbor)
- Confidence threshold + “retry” behavior
- Local actions (alerts / simple UI)

### Phase 2: Usability hardening
- Context modes and guided flows
- Caregiver admin screen (relabel, review logs, add samples)
- Confusion analysis (which intents collide)

### Phase 3: Integration
- Smart home (MQTT / Home Assistant / HomeKit via Shortcuts)
- Optional OVOS bridge for skills and broader integrations

### Phase 4: Reliability upgrades
- Contact mic
- Sensor fusion (EMG/vibration) if needed

---

## Repo Structure

- `README.md` (this overview)
- `docs/system-design.md` (detailed architecture)
- `docs/mobile.md` (phone constraints + on-device inference)
- `docs/privacy-security.md` (data handling + consent)
- `docs/prototype-checklist.md` (practical build checklist)

---

## Disclaimer

This repository describes a technical concept and prototype approach. For real-world assistive use, evaluate safety, privacy, accessibility, clinical needs, and regulatory requirements in your jurisdiction.
