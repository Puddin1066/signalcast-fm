# AGENTS.md

## Mission

Adapt this repository from WRIT-FM, a music-forward AI radio runtime, into SignalCast, a source-grounded professional briefing engine.

The first commercial target is **Ocean State BioSignal**: a Rhode Island life science media and venture-intelligence station that produces source-grounded audio/script briefings, transcripts, show notes, venture notes, and sponsor notes.

## Non-negotiable constraints

- Do not remove or break existing WRIT-FM behavior.
- Preserve the `writ` CLI, tmux runtime, station configuration model, Icecast/YouTube streaming path, and existing content generator behavior unless a task explicitly asks otherwise.
- Add SignalCast as a parallel briefing mode, not as a rewrite.
- Keep changes local-first and file-based for now.
- Do not add SaaS auth, Stripe, dashboards, databases, queues, or hosted infrastructure unless explicitly requested.
- Prefer small, testable modules over large rewrites.
- Do not invent scientific, company, funding, or clinical claims. Use only provided source bundles or explicit source configs.

## Preferred implementation shape

Add new functionality under:

```text
mac/source_ingestion/
mac/briefing/
config/sources/
config/briefing_formats/
config/clients/
output/briefing_episodes/
```

The initial target command is:

```bash
./writ briefing generate ocean-state-biosignal
```

It should create a timestamped episode folder under:

```text
output/briefing_episodes/ocean-state-biosignal/<episode_id>/
```

with these artifacts:

```text
sources.json
episode_plan.json
script.md
transcript.md
show_notes.md
venture_notes.md
sponsor_notes.md
```

## First station identity

Station id:

```text
ocean-state-biosignal
```

Positioning:

A calm, skeptical, commercially literate briefing station covering Rhode Island life science commercialization, translational research, startup formation, venture opportunities, and strategic sponsorship.

## Two-host format

Use two host roles by default:

- **Anchor**: concise factual summary; explains source material clearly.
- **Venture Skeptic**: asks why it matters commercially; identifies gaps, diligence questions, partners, buyers, and sponsor angles.

Avoid fake morning-radio banter. Avoid boosterism. Prefer clear commercial reasoning.

## Source-grounding rules

Every factual claim in scripts should be traceable to `sources.json` or clearly labeled as interpretation.

Use language such as:

- "Based on the provided source..."
- "The commercial interpretation is..."
- "A diligence question is..."

Do not fabricate citations, study results, company histories, funding amounts, trial outcomes, or partnerships.

## Testing expectations

Add or update tests when adding source ingestion, episode planning, artifact generation, or CLI pathways.

At minimum, test that:

- a sample source bundle can be loaded;
- an episode plan can be generated;
- all required artifact files are written;
- missing or empty source bundles fail gracefully.

## Coding style

- Python 3.11+ style.
- Use dataclasses where useful for simple structured artifacts.
- Use type hints for public functions.
- Keep file IO explicit and simple.
- Prefer YAML config for station/client/source/format settings.
- Avoid hidden network calls in tests.
- Avoid adding heavyweight dependencies unless necessary.

## Documentation expectations

When adding a new SignalCast feature, update at least one of:

```text
docs/SIGNALCAST_ADAPTATION_PLAN.md
docs/RI_LIFE_SCIENCE_SIGNALCAST_STRATEGY.md
docs/CODEX_IMPLEMENTATION_PRD.md
README.md
```

## Definition of done for the first vertical slice

A local developer can run:

```bash
./writ briefing generate ocean-state-biosignal
```

and receive a complete draft episode artifact pack using sample/local sources, without starting Icecast, music generation, or the WRIT-FM streaming runtime.
