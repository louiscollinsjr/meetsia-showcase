# Meet Sia — AI Job Coach That Finds Skills You Didn't List

**Repo name:** `meetsia-showcase`
**Status:** Working prototype, built as a persona on top of the MeetAI platform.

## The Problem

Job seekers usually search with the keywords already on their résumé — which means they only ever find roles that match what they've already labeled themselves as. Meet Sia is a voice + chat AI job coach that reads a person's actual background (not just their résumé's keyword list) and infers latent, transferable skills — surfacing roles the person qualifies for but wouldn't have thought to search for.

## My Role

Designed and built the assistant's reasoning approach (skill inference from unstructured background, not keyword matching) and the supporting data pipeline that gives it real job-market data to reason over.

## Architecture

- **Backend** — FastAPI (Python)
- **LLM** — local model (Ollama/Llama 3.2) for development, swappable to Claude/GPT in production
- **Database** — SQLite for local dev, Postgres (Supabase/Neon) in production
- **Companion data pipeline (`getWork-run`)** — a separate service that continuously collects job postings from free/open sources into a searchable database, giving the assistant real market data to match candidates against rather than relying on the LLM's own (often stale) knowledge of what jobs exist
- **Integration** — designed as a persona endpoint on the shared MeetAI backend platform, reusing its voice/chat infrastructure

## Notable Decisions & Challenges

- The core hard problem: getting an LLM to infer *transferable* skills from a messy work history without hallucinating qualifications — this required grounding suggestions against real job postings rather than letting the model free-associate.
- Building `getWork-run` as a standalone pipeline (rather than calling a paid jobs API) to keep the project self-funded and to have a real, inspectable dataset for testing match quality.
- Chose a local-first LLM setup for development so iteration on prompting/reasoning didn't rack up API costs before the approach was validated.

## Outcomes

Working end-to-end prototype: resume/background in, ranked non-obvious role suggestions out, backed by a real self-collected jobs dataset rather than a demo/mock database.

## What's Redacted

This is a redacted mirror. Excluded: the live jobs database contents, any real user résumé/background data used in testing, and production API keys. Included: architecture, the skill-inference approach, and the data pipeline design.

## Architecture Diagram

```mermaid
graph LR
  User["Background / Résumé Input"] --> Infer["Skill Inference (LLM)"]
  Jobs["getWork-run Pipeline"] --> DB[("Jobs Database")]
  DB --> Match["Matching Engine"]
  Infer --> Match
  Match --> Suggestions["Ranked Role Suggestions"]
```

## Screenshots to Capture

1. The chat/voice interface showing an example inferred-skill suggestion
2. A view of the jobs database/pipeline output (sanitized/sample data)

*(Drop images into the `screenshots/` folder in this repo — see the placeholder file there for naming suggestions.)*
