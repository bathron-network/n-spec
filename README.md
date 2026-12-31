# BATHRON — consensus engine N

BATHRON is a project for programmable settlement rooted in Bitcoin: agreements
that complete only when a fact, such as a Bitcoin payment, has been verified.
It is designed as a separate chain whose nodes check Bitcoin themselves.
Its application draft defines one settlement asset, M0, created only by burning
bitcoin. A burn is irreversible and gives no claim on Bitcoin.
N is the consensus engine: it decides which history of that chain counts.

This repository contains the specification and its evidence, not node software.

> **N v0.7 — Architecture Frozen Candidate. Not mainnet-qualified. Not production-ready.**

## What N contributes

N uses one producer per slot, selected from a registry of burned Bitcoin
tickets with a Bitcoin-derived seed. Valid chains are ranked by production
score, then by a public tie-break independent of block content.

There is no committee, quorum or vote, and no native finality.
Commitments found in Bitcoin transactions (“fingerprints”) can make a node
halt (STOP); they never promote a branch.

Bitcoin provides origins and verifiable facts. Application rules carry
conservation obligations. N chooses a history. These are separate
responsibilities: consensus alone does not establish application correctness.

Quantitative claims apply only within the published domain H_N: stated limits
on network delay, clock error, adversarial weight and honest availability.
Outside that domain, N makes no quantitative claim.

## Project status

Read [STATUS.md](STATUS.md) for current progress, implementation and network
information, published evidence and remaining qualification work.

“Frozen” refers to the consensus architecture. It does not mean that
implementation or qualification is complete. The
[freeze criteria](qualification/CRITERES-GEL-v0.7.md) explain the decision and
its reservations; the
[qualification requirements](qualification/EXIGENCES-QUALIFICATION-v0.7.md)
define the obligations that follow it.

The [journey](JOURNEY.md) explains the earlier designs, counterexamples,
architecture freeze and proposed route towards deployment. It distinguishes
public evidence from work whose supporting material is not published.

## Read this repository in ten minutes

1. **Minutes 0–2 — Status.** Read [STATUS.md](STATUS.md), including the limits
   beside each result.
2. **Minutes 2–4 — Rationale.** Read [Why N](docs/WHY-N.md), especially the
   abandoned alternatives, the property split and the published domain.
3. **Minutes 4–6 — What failed.** Read [Attacks and counterexamples](docs/ATTACKS.md).
   Follow one result to its report or trace.
4. **Minutes 6–8 — Rules and obligations.** Read the preamble of
   [N-SPEC v0.7](spec/N-SPEC-v0.7.md), then the
   [qualification requirements](qualification/EXIGENCES-QUALIFICATION-v0.7.md)
   (both in French; WHY-N §§8–9 gives an English summary).
5. **Minutes 8–10 — Evidence.** Compare a claim with its configuration,
   recorded result and reservation using the verification route below.

The normative specification, application draft and most technical reports
are in French. WHY-N and ATTACKS also have French versions.

## How to verify

Begin with one claim, not with the size of the repository.

For the registry correction, compare the recorded directed replays
[without rule A](formal/modele-v0.6/logs/MC_v6_replay_spec_off.log) and
[with rule A](formal/modele-v0.6/logs/MC_v6_replay_spec_on.log), then read the
[v0.6 report](formal/modele-v0.6/RAPPORT-TLA-N-v0.6.md).
The first violates RegistryImmutable; the second completes without a
violation. Each explores nine states. This comparison checks the correction
on one fixed path of that model, not the whole protocol.

Earlier reports keep their original “freeze blocked” conclusions; the freeze
criteria explain the later decision.

For the retained parameter point, inspect
[the calculation](analysis/cp-reg/derivation/check_v07_point.py) and
[its recorded output](analysis/cp-reg/derivation/results/check-v07-point.jsonl).
The calculation uses published curves rather than launching a new
simulation. Read the record with K_reg = 2,750, b = 1,630 and Q_B = 1:
it gives ε_H ≈ 4.6·10⁻¹⁰, against a target of 10⁻⁹.
The Q_B = 256 records miss that target and are not qualified.
The tail is extrapolated, and proof composition remains a qualification
obligation.

[STATUS.md](STATUS.md#how-to-verify) gives prerequisites, replay instructions
and known limitations of the public extract.

A bounded PASS applies only within the stated model and bounds.
A witness establishes reachability, not an occurrence rate.
An interrupted exploration remains INCOMPLETE. NT means not tested.

## Public repositories

| Repository | Role |
|---|---|
| [n-spec](https://github.com/bathron-network/n-spec) | Specification, application draft, models, analyses and project status. Curated extract of a private research log; it contains no node software |
| [bathron-core](https://github.com/bathron-network/bathron-core) | Historical DMM node, a controlled export; does not implement N |
| [bathron-explorer](https://github.com/bathron-network/bathron-explorer) | Historical DMM explorer |
| [bathron-network.github.io](https://github.com/bathron-network/bathron-network.github.io) | Website and explanatory documentation |

## Specifications and application scope

[N-SPEC v0.7](spec/N-SPEC-v0.7.md) defines the consensus engine.
[APP-SPEC v1](app/APP-SPEC-v1-draft.md) is an application draft, not a normative
specification for a network and not an authorisation to create a genesis.

The frozen consensus text retains historical M0/M1 application terminology.
APP-SPEC's “Note sur M0/M1 dans N-SPEC v0.7” and GEN-3 explain the M0-only
application reading without rewriting the frozen engine.

The specification, analyses and reviews are produced with AI models,
OpenAI Codex and Anthropic Claude.
Model reviews do not constitute an external audit. See
[STATUS.md](STATUS.md) for the published review record.


## Published domain H_N (summary, §17 of the spec)

| | |
|---|---|
| Slot `τ` | 10 s (derived from a network bench; 6 s was too close to block-propagation limits) |
| Network | W1-class links (RTT ≲ 170 ms, loss ≲ 0.5 %), ≤ 2 relay hops, clocks ≤ 100 ms |
| Adversary / availability | β ≤ 0.30 of total weight, honest availability d ≥ 0.70, so effective honest production h ≥ 0.49 |
| Risk target | ε_H = 10⁻⁹ over 10 years (Bitcoin seed grinding Q_B = 1; Q_B = 256 not qualified) |
| Derived (conditional; `analysis/cp-reg/derivation/check_v07_point.py` gives ε_H ≈ 4.6·10⁻¹⁰ at Q_B = 1; tail extrapolated below 10⁻¹⁴; composition remains a proof sketch under QR-6) | `K_reg` = 2 750 slots, `registry_min_blocks` = `maxreorg` = 1 630, delivery density 43/100, default delivery depth K(10⁻⁶) = 739 blocks |
| New or long-absent nodes | Outside the CP_reg claim until they initialise from a recent authenticated origin (weak subjectivity) |

Outside H_N, N makes **no quantitative claim**.

## Layout

| Path | Content |
|---|---|
| `STATUS.md` | Current project status, network availability, evidence and qualification limits |
| `JOURNEY.md` | Historical development, published evidence, unpublished work and intended qualification stages |
| `spec/` | Normative spec v0.7 and changelog |
| `app/` | Application spec v1, draft (decided rules only; gate RA not passed) |
| `docs/` | WHY-N, ATTACKS (EN + FR) |
| `qualification/` | Freeze criteria, qualification requirements QR-1…QR-10, network bench synthesis |
| `analysis/cp-reg/` | Common-prefix analyses (two separately produced AI-model analyses using different methods), first-divergence lemma, deep pivot, delivery profile, consistency check, `derivation/` (K(ε) and K_reg derivation, reproducible) |
| `formal/` | TLA+ models v0.5 and v0.6, plus extensions (campaign logs, mutations, witnesses). `tla2tools.jar` is not included; see [STATUS.md](STATUS.md#how-to-verify) for the recorded tool version, prerequisites and replay limits |
| `bench/` | Network bench tools (`nbench.py`, runners, analysis, `plate.py`), results, sanitized raw data of the realistic-load run (hosts anonymised) |

## Provenance and paths

This repository is a curated extract of a private research log.
- `DIRECTION.md`, `MANDAT-*.md`, earlier N-SPEC versions (v0 to v0.6), earlier engine studies and some blind-review reports are
  **not published here**. References to them record provenance; claims resting only on those sources cannot be independently checked from this extract.
- Historical research paths map as follows: `etudes/n-spec/N-SPEC-v0.7.md` → `spec/N-SPEC-v0.7.md`;
  `etudes/n-spec/cp-reg/` → `analysis/cp-reg/`; `etudes/n-spec/tla/` → `formal/`;
  `etudes/n-spec/banc-reseau/` → `bench/`; freeze criteria, qualification requirements and the bench synthesis → `qualification/`.
- Use the public-tree commands and replay limitations in [STATUS.md](STATUS.md#how-to-verify).
- Bench hosts are named `vps1`, `vps2`, `mac` (roles only); peer addresses are replaced by `HOST_A/B/C`.

Status vocabulary used throughout: bounded exhaustive PASS, PASS under hypotheses, expected FAIL of a mutation, real normative FAIL,
witness, INCOMPLETE (≠ PASS), NT (not tested), analytic, Monte-Carlo, extrapolation.

## Changing the architecture

The architecture is frozen. It changes only on a **counterexample**, an **invariant violation**, an **implementation impossibility**, or a
**real measurement incompatible with H_N**. A wrong parameter value is corrected in H_N, not by new mechanics.

Issues with a minimal counterexample are welcome.

## License

- **Code** (scripts, simulators, bench tools, TLA+ modules and model configurations, under `analysis/`, `bench/` and `formal/`): MIT, see
  [LICENSE](LICENSE).
- **Documents** (the specification, changelog, docs, qualification, analysis and campaign reports, tables and figures, all `*.md` files):
  Creative Commons Attribution 4.0 International (CC BY 4.0), see [LICENSE-docs](LICENSE-docs).
- Data files produced by the tools (logs, CSV, JSON, archives) follow the license of the documents (CC BY 4.0).

Copyright (c) 2026 The BATHRON developers.

## What is (not) evidence here

The extract retains some development, preliminary and interrupted runs for provenance.
Their presence does not make them qualification results. Retained interruptions remain INCOMPLETE.
Machine-specific paths in published logs have been sanitised.
A log is evidence only for the status it records, within the bounds and assumptions of its model.
See [STATUS.md](STATUS.md#how-to-verify) for launcher configuration, replay limitations and the distinction between historical hashes and a public-tree manifest.
