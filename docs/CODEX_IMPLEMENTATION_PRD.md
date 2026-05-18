# CODEX IMPLEMENTATION PRD

## Project

SignalCast FM

## Repository

`Puddin1066/signalcast-fm`

## Context

This repository began as WRIT-FM, a music-forward AI radio runtime.

The repo already contains:

- tmux orchestration
- station runtime management
- Icecast streaming
- YouTube relay support
- content generation loops
- Kokoro TTS integration
- station personas
- schedule-based generation
- local-first operational behavior

The project is being adapted into SignalCast:

> a source-grounded professional briefing engine.

The first niche target is Rhode Island life science commercialization and venture intelligence.

## Core thesis

The most valuable use of this architecture is not generic AI radio.

The valuable use is recurring source-grounded intelligence briefings for high-value niches.

The first implementation target is:

```text
ocean-state-biosignal
```

A Rhode Island life science briefing station.

## Product goal

Generate recurring briefing episodes from structured source bundles.

Each episode should produce:

- briefing scripts
- transcripts
- show notes
- venture notes
- sponsor notes
- optional audio rendering later

## Initial CLI goal

Implement:

```bash
./writ briefing generate ocean-state-biosignal
```

The command should:

1. Load a station/client config.
2. Load a source config.
3. Build a source bundle.
4. Generate an episode plan.
5. Generate a two-host briefing script.
6. Generate transcript and notes artifacts.
7. Save all artifacts to a timestamped episode directory.

## Initial directory additions

```text
config/clients/
config/sources/
config/briefing_formats/
mac/source_ingestion/
mac/briefing/
output/briefing_episodes/
```

## Initial file targets

### Config files

```text
config/clients/ocean_state_biosignal.yaml
config/sources/ocean_state_biosignal_sources.yaml
config/briefing_formats/ri_life_science_signal.yaml
```

### Source ingestion modules

```text
mac/source_ingestion/__init__.py
mac/source_ingestion/source_bundle.py
mac/source_ingestion/rss_ingest.py
mac/source_ingestion/local_sources.py
```

### Briefing modules

```text
mac/briefing/__init__.py
mac/briefing/episode_planner.py
mac/briefing/dialogue_script_generator.py
mac/briefing/citation_guard.py
mac/briefing/briefing_renderer.py
```

## Episode artifact structure

Expected output:

```text
output/briefing_episodes/ocean-state-biosignal/<episode_id>/
```

Expected files:

```text
sources.json
episode_plan.json
script.md
transcript.md
show_notes.md
venture_notes.md
sponsor_notes.md
```

## Two-host briefing model

### Host 1: Anchor

Responsibilities:

- factual summarization
- concise scientific explanation
- source-grounded statements
- calm and professional tone

### Host 2: Venture Skeptic

Responsibilities:

- commercial interpretation
- challenge assumptions
- identify diligence gaps
- discuss sponsors, partners, acquirers, buyers, or investors
- avoid hype

## Tone requirements

The generated material should sound:

- thoughtful
- commercially literate
- concise
- source-grounded
- skeptical but constructive

Avoid:

- startup hype language
- fake radio energy
- overuse of superlatives
- fabricated certainty
- exaggerated optimism

## MVP boundaries

Do NOT build:

- dashboards
- authentication
- Stripe integration
- hosted SaaS infrastructure
- vector databases
- long-running orchestration systems
- autonomous publishing loops
- advanced UI

The first milestone is a working local briefing generation pathway.

## Source strategy

Use local/static source bundles first.

Later source ingestion can include:

- RSS
- PubMed
- ClinicalTrials.gov
- NIH RePORTER
- Brown/URI news feeds
- company press releases
- patent exports

But the first implementation should succeed without external APIs.

## Success criteria

The first successful output should be:

1. understandable,
2. commercially interesting,
3. factually grounded,
4. worth forwarding to a Rhode Island life science stakeholder.

## Initial implementation philosophy

Prefer:

- deterministic local workflows,
- transparent file outputs,
- inspectable intermediate artifacts,
- modular Python utilities,
- incremental capability.

Avoid:

- giant abstractions,
- premature infrastructure,
- over-automation,
- hidden state.

## Recommended implementation sequence

### Phase 1

Implement:

- source bundle schema
- episode planner
- artifact generation
- local test source ingestion

### Phase 2

Implement:

- dialogue generation
- citation guard
- transcript formatting
- venture notes generation

### Phase 3

Implement:

- Kokoro rendering integration
- audio assembly
- intro/outro support

### Phase 4

Implement:

- RSS publishing
- static transcript pages
- optional YouTube publishing

## Important architectural principle

SignalCast is not fundamentally a podcast app.

It is:

> a continuously operating synthetic media and intelligence orchestration framework.

The podcast is one output format.
