---
title: DataEngineX Philosophy - How We Build
slug: philosophy
description: TheDataEngineX philosophy - one discipline across data, ML, and AI. Definitions as code, gates before claims, a receipt for every run.
template: page
---

## One discipline, three pillars

We help small businesses know what is true, see what is
coming, and act on it. Three pillars carry that promise, and
one discipline runs underneath all three:

- **CLARITY** - what is true? (the Data System)
- **FORESIGHT** - what will happen? (the ML System)
- **ACTION** - what to do, and help doing it (the AI System)

The discipline: everything is defined as code, checked by a
contract or an evaluation gate before it ships, and proven
by a receipt for every run - data pipeline, model training,
prediction, or AI session. If a number, forecast, or answer
cannot show where it came from, how it was checked, and what
it cost, it does not ship.

## The layers

| Layer | Repository | What it is |
|-------|-----------|------------|
| Layer 0 - foundation | **dataenginex** | Python-first definitions, contracts, and one local engine on DuckDB. No UI, no accounts, no cloud. |
| Layer 1 - runtime | **dex-studio** | Loads and runs DataEngineX projects. One image, identical on a laptop and in the cloud. |
| Layer 2 - apps | domain apps, **dex** (AI services) | Applications built on the foundation: domain apps per vertical, and AI services over the data the foundation certifies. |

Apps depend on the foundation, never the other way around.
The foundation is Apache-2.0 licensed.

## What we don't do

| Anti-pattern | Our approach |
|--------------|--------------|
| Numbers without provenance | Every result carries its receipt |
| Models that ship on hope | A model ships only if it beats the naive baseline - and an honest "the data cannot support this forecast" is a valid result |
| AI answers without sources | Claims carry citations or the system refuses |
| Cloud-only lock-in | Parse, check, local run, receipts, and serving work without our cloud - contractually |
| Separate tools per pillar | One definitions format and one gate discipline across data, ML, and AI |

## Status

The platform is under construction, milestone by milestone,
in the open. The foundation's definition models, engine,
state store, and receipts exist and are tested; the rest is
design with named gates, and we say so. The full design
lives in the dataenginex repository under `docs/`.
