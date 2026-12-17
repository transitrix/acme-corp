---
id: ADR-2026-12-17-pin-methodology-9-0-0
title: "Propose Methodology 9.0.0 for the reference model"
status: proposed
date: "2026-12-17"
author: agent
source: ad-hoc
relates_to: []
superseded_by: null
---

## Context

Methodology [release preparation #691](https://github.com/transitrix/methodology/pull/691) proposes version 9.0.0. The current accepted reference-model pin is 7.0.0. Existing proposals #101 and #102 target 8.0.0; they remain separate records and are not closed or accepted by this proposal.

## Decision

Propose a 9.0.0 target pin. This decision is not in force. Keep the companion draft unmerged until the source release exists, both the 7-to-8 and 8-to-9 migration guides have been reviewed and applied through the approved process, exact tooling and model validation have been recorded, and a human separately ratifies this record. Do not skip the intermediate compatibility review because the target pin names 9.0.0.

## Consequences

No model records, relations, validators, installed tools or source evidence are changed by this proposal. It does not infer component ownership or migrate Acme automatically. Skills, ingest CLI, vocabulary and whole-repository validator alignment require their own evidence. Studio compatibility and ArchiMate XML export are not asserted. Preserve prior diagnostics and do not accept unknown results as passing checks.
