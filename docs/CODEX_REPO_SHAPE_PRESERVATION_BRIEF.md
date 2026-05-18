# Codex Brief: Preserve Repo Shape While Re-theming WRIT-FM for Rhode Island Life Science

## Core instruction

Assume the existing WRIT-FM repo works.

Do **not** rebuild the architecture.

Do **not** convert it into a generic podcast app, SaaS dashboard, or unrelated content pipeline.

The task is to preserve the existing repo shape and repopulate the existing station inputs, schedules, personas, prompts, and source material so the same runtime becomes a Rhode Island life science media and venture-intelligence station.

## Desired adaptation model

This is a re-skin plus targeted content-input extension, not a rewrite.

The adaptation should mostly happen through:

- station configuration
- show schedule configuration
- host/persona definitions
- prompt templates
- topic banks
- local source bundles
- output naming
- README/documentation additions

Only add new code where the existing repo has no clean place for source-grounded briefing inputs.

## Preserve these repo shapes

### Existing runtime shape

Keep:

```text
writ
mac/station_config.py
mac/feeder.py
mac/api_server.py
mac/operator_daemon.sh
mac/listener_daemon.sh
mac/content_generator/
config/stations.yaml
config/schedule.yaml
output/
```

### Existing mental model

Keep the idea of:

- stations
- hosts
- shows
- schedules
- generated talk segments
- optional music bumpers
- output queues
- local runtime
- streaming mounts
- public now-playing APIs

### Existing command shape

Existing commands should continue to work:

```bash
./writ start
./writ start all
./writ generate talk
./writ generate music
./writ status
```

New commands may be added only if needed, but should feel native to the existing CLI.

Preferred additions:

```bash
./writ --station ocean-state-biosignal generate talk
./writ briefing generate ocean-state-biosignal
```

The first command is preferable if the existing talk generator can be adapted through config and prompts.

## Station identity

Add or support a station named:

```text
ocean-state-biosignal
```

Call sign:

```text
OSBS-FM
```

Mount:

```text
/ocean-state-biosignal
```

Genre:

```text
Life Science Intelligence
```

Description:

```text
Rhode Island life science, translational research, and venture intelligence.
```

## Content transformation

Replace generic AI radio content with Rhode Island life science programming.

### Existing WRIT-FM concept

Music-forward AI radio with AI hosts and talk breaks.

### New SignalCast concept

Source-grounded professional media station for Rhode Island life science venture intelligence.

## Shows to configure

Use the existing show/schedule mechanism where possible.

Create shows such as:

```text
morning_biosignal_brief
translational_signal_watch
venture_skeptic_hour
founder_pi_spotlight
sponsor_signal_map
clinical_catalyst_watch
```

## Host personas

Replace or extend the existing host/persona set with Rhode Island life science roles.

Recommended roles:

### The Anchor

- calm factual narrator
- explains what happened
- cites source material
- keeps the episode grounded

### The Venture Skeptic

- asks what matters commercially
- identifies diligence gaps
- pushes back against hype
- maps technologies to buyers, funders, and partners

### The Translator

- explains academic-to-industry translation
- connects Brown, URI, hospitals, and companies
- explains why scientific work might or might not become investable

### The Sponsor Scout

- identifies potential sponsor categories
- discusses tools, reagents, CROs, diagnostics, AI, and service companies
- maps non-obvious ecosystem partners

## Prompt behavior

Prompt templates should instruct generation to:

- use source-grounded facts;
- separate fact from interpretation;
- avoid regional boosterism;
- explain scientific terms briefly;
- include commercial relevance;
- include skepticism;
- identify next diligence questions;
- identify potential partners or sponsors;
- maintain a calm professional tone.

Avoid:

- fake radio banter;
- generic hype;
- invented facts;
- invented funding rounds;
- invented clinical data;
- exaggerated claims about Rhode Island.

## Data input strategy

Start with static/local curated inputs, not external API integrations.

Add sample/local source bundles under a repo-native path such as:

```text
config/source_bundles/ocean_state_biosignal/sample_sources.yaml
```

or:

```text
data/ocean_state_biosignal/sample_sources.json
```

Use those source bundles to drive talk generation or briefing generation.

## Source categories to encode

Include source categories rather than hard-coded claims.

Recommended categories:

- Brown University research news
- Brown Technology Innovations
- URI research and technology transfer
- Brown University Health / Lifespan clinical research
- Care New England research and innovation
- RI Bio news and events
- Slater Technology Fund portfolio and news
- Rhode Island Commerce innovation announcements
- NIH RePORTER awards
- SBIR/STTR awards
- ClinicalTrials.gov records
- PubMed papers
- USPTO / patent exports
- local company websites
- local founder or PI profiles
- conference/event programs

## Output adaptation

Keep the existing output model, but name artifacts for the RI station.

Existing audio/talk outputs can remain under station-specific output directories.

Add structured episode exports only where needed:

```text
output/stations/ocean-state-biosignal/
output/briefing_episodes/ocean-state-biosignal/
```

## First minimum viable adaptation

The first useful adaptation is not full automation.

It is:

1. Add the `ocean-state-biosignal` station config.
2. Add RI life science show schedule entries.
3. Add RI life science host/persona definitions or prompt variants.
4. Add a sample source bundle.
5. Make `./writ --station ocean-state-biosignal generate talk` produce RI life science talk segments.
6. Save generated scripts/audio using existing output conventions.

If the existing `talk_generator.py` is prompt-driven enough, prefer modifying prompts/configuration rather than building a parallel engine.

## When to add new code

Add new modules only if required for source bundle loading or structured episode output.

Allowed additions:

```text
mac/source_ingestion/local_sources.py
mac/briefing/source_context.py
mac/briefing/episode_artifacts.py
```

Do not build a full ingestion framework until a single sample episode is compelling.

## Definition of done

The repo shape is preserved if:

- original WRIT-FM commands still work;
- existing station runtime remains intact;
- the new RI station is added as another station identity;
- generation still flows through the existing station/show/persona/talk pathway when possible;
- new files are additive and config-first;
- the first RI life science talk segment can be generated locally.

## Codex task framing

When implementing, think:

> "How do I make the current radio station system speak Rhode Island life science venture intelligence?"

Do not think:

> "How do I design a new podcast platform?"

The repo already has the platform shape. The job is to repopulate the station universe.
