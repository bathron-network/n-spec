# N — project status

Last reviewed: 31 December 2026.

**N v0.7 — Architecture Frozen Candidate. Not mainnet-qualified. Not production-ready.**

This page is the canonical record of project progress, network availability,
qualification status and the scope of the published evidence.

## At a glance

N is the consensus engine being built for BATHRON: one producer per slot, no
committee, no quorum and no native finality.

| Stage | State |
|---|---|
| Consensus architecture (v0.7) | Frozen, with documented reservations |
| Application specification | Draft; gate RA not passed |
| Node implementation | In private development |
| Private test network | In preparation |
| Qualification QR-1 to QR-10 | Open in the published record |
| External audit | Not done |
| Public testnet | Not open; no date announced |

The sequence implementation, simulation, fuzzing and extended network bench
is retained.

> **Published requirement amended — 31 December 2026, by decision of the project owner.**
> An external audit is required before any BATHRON network carries value. The
> order published until now placed it before the public testnet; that
> requirement is relaxed, and a completed external audit is no longer a
> condition for opening the public testnet. The frozen specification text and
> freeze tag are unchanged.

Public testnet still presupposes acceptance of QR-1 to QR-9.
QR-6 and QR-7 keep their requirements, acceptance criteria and phases, and
remain due before public testnet.
See the [qualification requirements](qualification/EXIGENCES-QUALIFICATION-v0.7.md).

## Network availability and commitments

No public network runs today. The DMM public testnet was shut down on
5 October 2026; its release packages, seed addresses and genesis hashes are
historical. No launch date has been announced.

No external audit has been completed. One is required before any BATHRON
network carries value; see [At a glance](#at-a-glance) for the amendment of
31 December 2026.

Key holders for the bootstrap keys (3-of-4) will be published before the public testnet.
This published commitment does not establish independent administration or
completed qualification. See the [release-key policy](spec/N-SPEC-v0.7.md#1211-politique-release).

The earlier public statements are preserved in the
[network-status record](https://github.com/bathron-network/bathron-network.github.io/blob/7bf14d2fa29adaebb5af0e88b0aff8aacae1fcce/docs/src/status.md),
[limitations page](https://github.com/bathron-network/bathron-network.github.io/blob/7bf14d2fa29adaebb5af0e88b0aff8aacae1fcce/docs/src/limitations.md)
and [project-method page](https://github.com/bathron-network/bathron-network.github.io/blob/7bf14d2fa29adaebb5af0e88b0aff8aacae1fcce/docs/src/how-this-project-is-built.md).
Current availability, audit status and fulfilment of these commitments are
maintained on this page.

## Frozen and draft material

The consensus architecture is frozen at
[`n-spec-v0.7-arch-freeze`](https://github.com/bathron-network/n-spec/tree/n-spec-v0.7-arch-freeze),
commit `6e2d593c45a68b658395d2e732f446b972eda5af`.
The normative text is [N-SPEC v0.7](spec/N-SPEC-v0.7.md), in French.
Its mechanics have not changed in the public revision reviewed here.

The freeze fixes the architecture; it does not close qualification.
The [freeze criteria](qualification/CRITERES-GEL-v0.7.md) record the accepted
reservations. The [qualification requirements](qualification/EXIGENCES-QUALIFICATION-v0.7.md)
define the remaining obligations and their acceptance criteria.

Architecture changes require a counterexample, an invariant violation, an
implementation impossibility, or a real measurement incompatible with H_N.
A wrong parameter value is corrected in H_N or a client profile.

[APP-SPEC v1](app/APP-SPEC-v1-draft.md) remains a draft. Gate RA has not been
passed; the draft is not normative for any network and authorises no genesis.
It defines M0 as the only settlement asset and explains how to read the
historical M0/M1 application terminology retained in the frozen N specification.

## Public material and implementation

The public material consists of the specification, application draft, formal
models, analyses, campaign records and network bench material indexed below.
The specification, qualification documents and most evidence reports are in French.

The [public repository directory](README.md#public-repositories) identifies
each repository's role and provenance.

The N node implementation is being developed privately and is not public.
Implementation candidates are built and tested privately; none is qualified.
No stable N binary is available.
No N binary has been released. The releases in the bathron-core repository
belong to the former DMM network.

The public [bathron-core](https://github.com/bathron-network/bathron-core)
repository contains the historical DMM implementation; it does not implement N.
The public [bathron-explorer](https://github.com/bathron-network/bathron-explorer)
repository is the historical DMM explorer.
An N explorer is being developed privately.

The N node implementation will be published when the public testnet opens.
The N node implementation and N explorer are intended for publication at
public testnet.

A private test network is being prepared.
Preparation is not a completed network campaign.
It is not the public testnet, is not open to outside participants, and closes
none of the published requirements: a public testnet still presupposes
QR-1 to QR-9 accepted.

## Published work and evidence

These are published results, not a claim that the node implementation has
passed qualification.

| Claim | Evidence | Scope | Reservation |
|---|---|---|---|
| The v0.7 architecture is frozen with documented reservations | [N-SPEC v0.7](spec/N-SPEC-v0.7.md), [changelog](spec/CHANGELOG-v0.7.md), [freeze criteria](qualification/CRITERES-GEL-v0.7.md) | Consensus mechanics and the published H_N domain | Architectural freeze is not mainnet qualification |
| An application specification has been published as a draft | [APP-SPEC v1](app/APP-SPEC-v1-draft.md) | Decided application rules and explicit reservations | Gate RA not passed; no genesis authorisation |
| Rule A passes the four modelled Bitcoin vectors; disabling it reproduces the four failures | [v0.6 report, including section 8](formal/modele-v0.6/RAPPORT-TLA-N-v0.6.md), [completion log](formal/modele-v0.6/logs/orchestrateur/MC_fast_on_10.log) | Exhaustive within the abstract model bounds | One vector completed in a separate uncapped run; the original capped result remains INCOMPLETE. Section 4 of the same report publishes unmutated counterexamples to the strong registry property, CP_reg and anchor agreement in models without a qualified network domain; rule A alone does not establish them |
| The v0.6 campaign detects all 13 listed mutations | [v0.6 report, section 5](formal/modele-v0.6/RAPPORT-TLA-N-v0.6.md), [detailed results](formal/modele-v0.6/RESULTATS-DETAILLES.md) | Sensitivity of the listed monitors to deliberate mutations | Expected mutation failures are not protocol failures or a global correctness proof |
| Four deep-pivot witnesses are published: three strict, and one from a restricted-adversary exploration | [deep-pivot report](analysis/cp-reg/PIVOT-PROFOND-TLA.md) | Reachability in reduced models: a synchronised node adopts the private branch after two or three disconnections, below the halt threshold | The strict unrestricted exploration remains INCOMPLETE; QR-4 remains open |
| Delivery-threshold non-interference has a bounded PASS | [delivery report](analysis/cp-reg/LIVRAISON-HN.md), [results](analysis/cp-reg/livraison-hn/RESULTATS.json) | Thirteen threshold classes, with witnesses and mutation checks | The brake is simplified; QR-5 requires a faithful model and implementation checks |
| The retained parameter point has a published conditional calculation | [calculation](analysis/cp-reg/derivation/check_v07_point.py), [recorded output](analysis/cp-reg/derivation/results/check-v07-point.jsonl), [derivation](analysis/cp-reg/derivation/DERIVATION-K.md) | K_reg = 2,750, b = 1,630, Q_B = 1 gives ε_H ≈ 4.6·10⁻¹⁰ under the stated assumptions | The tail is extrapolated, composition remains a proof sketch, and Q_B = 256 is not qualified |
| Network measurements and a slot-duration analysis are published | [r1 report](bench/RESULTATS-r1.md), [r2 report at the retained 100 ms validation allowance](bench/RESULTATS-r2-dval100.md), [250 ms sensitivity variant](bench/RESULTATS-r2-dval250.md), [synthesis](qualification/SYNTHESE-BANC-TAU.md), [r2 raw archive](bench/data/r2.tar.gz) | European measurements and WAN emulation used to inform τ; multi-hop figures are extrapolated from one-hop samples | Not a qualification of a real N client across the required deployment domain; r1 raw data is not included |

The [falsification history](docs/ATTACKS.md) records counterexamples and their
consequences. Some earlier studies and blind-review reports are not published;
their summaries are not independently replayable evidence.

## How to verify

Read the report and configuration associated with each result before replaying it.
A bounded PASS applies only to the model, assumptions and bounds used.
A witness establishes reachability. An interrupted exploration is INCOMPLETE,
never PASS. NT means not tested.

For the numerical check, use Python 3.9 or later and NumPy. The simulator
documentation records NumPy 2.0.2 for its campaign; Pillow is needed only for PNG
rendering. From the repository root:

```sh
python3 -B analysis/cp-reg/derivation/check_v07_point.py
```

This reads the published DP curves and does not launch a new simulation.
The last digits may vary with the NumPy build. Compare its six output records with
[check-v07-point.jsonl](analysis/cp-reg/derivation/results/check-v07-point.jsonl),
including the `extrapolated` field. Numerical agreement does not discharge the
proof assumptions.

For TLC, use Python 3.9 or later, JDK 21 with both `java` and `javac`, and
TLC 2.19 of 8 August 2024, revision `5a47802`.
The JAR is not included. Download it from the [TLA+ project releases](https://github.com/tlaplus/tlaplus/releases), compare its SHA-256 with the value below, and place it at
`formal/modele-v0.6/tla2tools.jar`; v0.5 uses a separate copy in
`formal/modele-v0.5/`.

The SHA-256 recorded for the campaign JAR is
`936a262061c914694dfd669a543be24573c45d5aa0ff20a8b96b23d01e050e88`
in [the campaign metadata](formal/modele-v0.6/logs/MC_fast_on_10.json).
This is a recorded value, not a fresh verification.

Use a separate working copy for replay. After configuring the launcher as
documented in [the v0.6 README](formal/modele-v0.6/README.md), a small directed
comparison is:

```sh
mkdir -p .replay-work
export TMPDIR="$PWD/.replay-work"
export TLC_JAVA="/absolute/path/to/jdk-21/bin/java"
TLC_WORKERS=1 TLC_RUN_LABEL=verification_01 \
  python3 -B formal/modele-v0.6/run.py \
  MC_v6_replay_spec_off MC_v6_replay_spec_on
```

The recorded outcomes are `FAIL` on `RegistryImmutable` with rule A disabled
and `PASS` with rule A enabled. Each is a nine-state directed replay, not an
exhaustive exploration of the protocol. Choose a new label for another run;
the v0.6 launcher refuses to overwrite an existing log.

Full campaigns can require substantially more resources. Their configurations,
limits and expected statuses are documented in
[formal/modele-v0.6/README.md](formal/modele-v0.6/README.md) and
[analysis/cp-reg/sim/README.md](analysis/cp-reg/sim/README.md).
The v0.5 launcher can overwrite delivered logs. The historical
`formal/modele-v0.5/correctif-registre/` campaign lacks local launcher files
required by its scripts and is not directly replayable from this extract.

Historical manifests and per-run hashes describe recorded deliveries or inputs.
They must not be presented as a fresh integrity certificate for an edited public
tree. Any public-tree manifest refresh must be separate from the original run
records.

## Qualification limits and review

The published qualification requirements retain their dated statuses.
All requirements QR-1 to QR-10 remain open in the published record.
Unpublished work closes none of them.
In particular, strict deep-pivot exploration, proof composition and anchor
compatibility at v0.7 parameters remain qualification obligations.

Public testnet presupposes acceptance of QR-1 to QR-9, including QR-6 and QR-7.
An external audit completed after public testnet cannot replace any of them.

The model families are not composed into a complete global proof.
The [coverage inventory](formal/modele-v0.6/COUVERTURE-SONDES.md) records
unqualified and untested properties. Application qualification is also incomplete.

N has no native finality and makes no quantitative claim outside H_N.
The conditional risk calculation is not a measured failure rate of a deployed network.

The specification, analyses and reviews are produced with AI models,
OpenAI Codex and Anthropic Claude, as described in the
[published project-method statement](https://github.com/bathron-network/bathron-network.github.io/blob/7bf14d2fa29adaebb5af0e88b0aff8aacae1fcce/docs/src/how-this-project-is-built.md).
Separate model analyses and blind model reviews do not constitute an external audit.
See [Network availability and commitments](#network-availability-and-commitments)
for current audit status and publication commitments.

## Security

Report exploitable findings privately under [SECURITY.md](SECURITY.md).
Use GitHub private vulnerability reporting if available, or email
`security@bathron.org`. Do not disclose exploitable details in a public issue.

The historical DMM Core is unsupported. Its security policy does not provide
a reporting route for N.
