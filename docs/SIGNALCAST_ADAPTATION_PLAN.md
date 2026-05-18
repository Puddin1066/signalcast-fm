# SignalCast Adaptation Plan

SignalCast is a source-grounded professional briefing layer built on top of the existing WRIT-FM station runtime.

The goal is not to replace WRIT-FM. The goal is to preserve the station-shaped architecture while adding a commercial briefing mode for high-value information niches.

## Strategic conclusion

The highest-value first embodiment is **BioSignal FM**, a weekly clinical-catalyst and translational biotech briefing station for investors, business development teams, consultants, and founders.

WRIT-FM proves that a local-first station runtime can coordinate scheduling, host personas, TTS, generated content, streaming, queues, and operator loops. SignalCast reuses that skeleton but changes the content universe from music-forward AI radio to source-grounded expert briefings.

## What stays intact

- `writ` CLI and tmux runtime
- station configuration model
- schedule-driven content concept
- host/persona abstraction
- generated audio artifact workflow
- Icecast and optional YouTube relay path
- output/state/log directory discipline
- local-first operating model

## What SignalCast adds

- source bundle ingestion
- briefing format configuration
- two-host dialogue script generation
- citation-aware script guardrails
- episode artifact packaging
- private/public briefing delivery path

## First commercial station

### BioSignal FM

BioSignal FM should produce concise, source-grounded biotech intelligence briefings.

Initial show format:

1. Cold open
2. Top signal
3. Skeptic pass
4. Commercial interpretation
5. Watchlist
6. Close

Initial host roles:

- **Anchor**: factual, concise, source-grounded summary
- **Skeptic**: commercially skeptical BD/investor interpretation

## MVP deliverables per episode

Each generated briefing should create:

- `sources.json`
- `episode_plan.json`
- `script.md`
- `transcript.md`
- `show_notes.md`

Audio rendering can be added after the text artifact path is stable.

## Initial implementation boundaries

Do not build SaaS accounts, billing, dashboards, or multi-tenant infrastructure yet.

Do not remove existing WRIT-FM music/talk station behavior.

Do not make AI-generated music central to the first product.

Do add a CLI-accessible briefing generation pathway that can be run locally and inspected.

## Near-term command target

```bash
./writ briefing generate biosignal
```

This should eventually create a timestamped episode folder under:

```text
output/briefing_episodes/biosignal/<episode_id>/
```

## Product test

The test is whether one generated BioSignal episode is useful enough to send to a biotech investor, consultant, or BD operator as a sample briefing.

Code elegance matters later. The first signal is whether the output is worth listening to or reading.
