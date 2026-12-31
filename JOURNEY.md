# BATHRON — the journey to N

This page records how the project reached the frozen N architecture and
what evidence supports that account. Current status belongs in
[STATUS.md](STATUS.md).

A published account establishes what the project has reported. It is not
equivalent to publishing the underlying study, implementation or test logs.
Where those materials are absent, this page says so.

The historical sequence below does not reopen the architecture.
N v0.7 remains an Architecture Frozen Candidate, not a mainnet qualification.

## From the earlier network to N

| Public evidence | Private work, not yet published |
|---|---|
| **The earlier Core.** [The historical Core README](https://github.com/bathron-network/bathron-core/blob/660298a/README.md) identifies the public software as legacy DMM and superseded by N. [Its quorum interface](https://github.com/bathron-network/bathron-core/blob/660298a/src/state/quorum.h) describes masternode production and operator voting for finality. This is the earlier implementation, not N. | The public export is not the complete development history. Its existence does not make the private history independently inspectable. |
| **Retirement of the earlier network.** [The Explorer maintenance page](https://github.com/bathron-network/bathron-explorer/blob/0e67ca7/maintenance/index.html) records the DMM public testnet shutdown on 5 October 2026. | — |
| **Why the direction changed.** [WHY-N §1–2](docs/WHY-N.md) records the move towards pure N and the abandonment of native irrevocability. The stated reasons include assumptions that ticket burns cannot enforce, the cost of voting and the consequences of partitions. These explain the later architectural choice; they are not a published finding that every earlier DMM mechanism was unsafe. | A complete DMM-specific retirement report is not included in this extract. The earlier DMM implementation and the later research candidate C must not be treated as the same design. |
| **Candidate C: sequencer and ticket-holder quorum.** [WHY-N §1](docs/WHY-N.md) and [ATTACKS §1](docs/ATTACKS.md) report bounded safety checks, exhaustive for one small configuration and partial for two larger ones, and rejection of the claim that burning alone guarantees a bound on adversarial weight. C was not discarded because a safety violation had been found. ATTACKS also reports a liveness latency issue when q = N−F−U exactly. Voting cost and witness economics also counted against adoption. | The original C studies, model campaign and reviews are not published here. The public summaries do not provide a replayable campaign. |
| **D, D2, D3 and the Bitcoin barrier.** [WHY-N §1](docs/WHY-N.md) and [ATTACKS §1](docs/ATTACKS.md) describe the limits encountered when seeking irrevocable decisions without a quorum. D and the barrier failed their stated goals; D2 required Bitcoin writes; D3 did not provide the desired free-payment property. The one-hop settlement object and clock ideas remained relevant. | The underlying studies are not included. No unpublished proof is claimed as independently verified. |
| **E/F, E2 and hybrid designs.** [WHY-N §1](docs/WHY-N.md) and [ATTACKS §1](docs/ATTACKS.md) summarize sampled certificates, E2, a chain with C checkpoints and per-object C decisions. The reported costs, assumptions and propagation of finality obligations did not justify adoption. | The original comparisons and reviews are not published. Their public summaries are rationale, not implementation qualification. |
| **Pure N.** [WHY-N §2](docs/WHY-N.md) records the owner's choice of pure N on 30 September 2026: one producer per slot, mechanical chain selection and no native finality. Inclusion, depth and stability under a policy replace an irrevocability claim. | — |

## From v0 to the architectural freeze

| Public evidence | Private work, not yet published |
|---|---|
| **v0 → v0.1.** [ATTACKS §4](docs/ATTACKS.md) reports problems with a Bitcoin reference taken at the tip and a tie-break based on block content. The recorded response was a buried Bitcoin reference and a tie-break independent of block content. | The original version texts and blind-review reports are not included. |
| **v0.2 / v0.2.1 → v0.3.** [ATTACKS §2 and §4](docs/ATTACKS.md) describes the temporal-filter problem and an equivocation tie that could stall progress. The recorded changes constrained the filter and allowed production to extend a tied tip. This is a summarized transition, not a complete changelog for every intermediate revision. | The intermediate specifications and reviews remain unpublished. |
| **v0.4: H1 becomes a detector.** [ATTACKS §2](docs/ATTACKS.md) records the finding that the temporal filter did not supply an independent selection rule. The retained invariant is that Bitcoin anteriority may restrict or halt, never promote a branch. | The original reviews are not included. |
| **v0.3/v0.4 → v0.5: registry locks removed.** [ATTACKS §3](docs/ATTACKS.md) reports divergent local registry locks and their operational consequences. The registry became a deterministic function of an old snapshot of the candidate chain. | The blind-review reports supporting this early transition are not published. |
| **v0.5: a registry counterexample survives a bounded PASS.** The [v0.5 report](formal/modele-v0.5/RAPPORT-TLA-N.md) and [registry-reorganisation trace](formal/modele-v0.5/logs/MC_spec_registryreorg.log) expose the mismatch between a snapshot measured in slots and reorganisation protection measured in blocks. A PASS from a different bounded configuration did not cover it. | — |
| **v0.6: conditional stability and rule A.** The [v0.6 report](formal/modele-v0.6/RAPPORT-TLA-N-v0.6.md) and [detailed results](formal/modele-v0.6/RESULTATS-DETAILLES.md) document the response. The directed replay [fails without A](formal/modele-v0.6/logs/MC_v6_replay_spec_off.log) and [passes with A](formal/modele-v0.6/logs/MC_v6_replay_spec_on.log). Each replay follows one fixed nine-state path. In the capped campaign, three of four vectors passed and one was INCOMPLETE; it passed in a separate uncapped run (section 8). All 13 listed mutations were detected. The report itself concludes “not qualified” and “freeze blocked”, because CP_reg and anchor compatibility were not qualified. The later freeze criteria explain the subsequent decision. The result does not qualify the private node implementation. | — |
| **v0.6: H1 ordering and the density brake.** [ATTACKS §2 and §4](docs/ATTACKS.md), the [v0.6 report](formal/modele-v0.6/RAPPORT-TLA-N-v0.6.md) and [detailed results](formal/modele-v0.6/RESULTATS-DETAILLES.md) describe ordering checks, veto changes and the slow exclusion lane. Nine ordering scenarios gave bounded PASS results, but their composition with the base selection rule is NT. A bounded counterexample shows that fingerprint frequency alone does not bound the freshness of proven progress. The direct temporal check of the brake is INCOMPLETE; an equivalent formulation passed within its bounds. | Some originating blind reviews are absent, even though later model material is public. |
| **v0.6: rule A is not unconditional registry agreement.** The [withheld-block trace](formal/modele-v0.6/logs/MC_replay_general_k1.log), [report](formal/modele-v0.6/RAPPORT-TLA-N-v0.6.md) and [coverage inventory](formal/modele-v0.6/COUVERTURE-SONDES.md) distinguish the conditional property from stronger claims that failed. CP_reg requires an explicit network domain; a bounded counterexample also produces incompatible anchors after separate deliveries, so anchor compatibility remains open (QR-9). | — |
| **Changing calendars and returning nodes.** [The L1 comparison](analysis/cp-reg/CONFRONTATION-LEMME-L1.md) and [model results](formal/modele-v0.6/lemme-L1/RESULTATS.md) support the distinction between synchronised nodes and new or returning nodes. A 15-state witness shows a returning node reaching a second registry. One general exploration in this set is INCOMPLETE. [N-SPEC §12.15](spec/N-SPEC-v0.7.md) records the recent authenticated-origin requirement. The published model is not an end-to-end implementation test of recovery. | — |
| **Deep pivot.** [PIVOT-PROFOND-TLA.md](analysis/cp-reg/PIVOT-PROFOND-TLA.md) publishes four witnesses in reduced models: a synchronised node adopts the private branch after two or three disconnections, below the halt threshold. The unrestricted strict exploration remains INCOMPLETE. The consequence is conditional probabilistic treatment and further qualification, not an unconditional protection claim. | — |
| **Network measurements and slot duration.** [The first bench report](bench/RESULTATS-r1.md), [the realistic-load report at the retained 100 ms validation allowance](bench/RESULTATS-r2-dval100.md), [its 250 ms sensitivity variant](bench/RESULTATS-r2-dval250.md) and [the synthesis](qualification/SYNTHESE-BANC-TAU.md) support the move from six-second to ten-second slots. The measurements and emulation have explicit geographic and modelling limits. Multi-hop figures are extrapolated from one-hop samples. [The second-run raw archive](bench/data/r2.tar.gz) is published; the first-run raw archive is not included. These reports do not establish deployment-wide performance of a real N client. | — |
| **Risk parameters and delivery policy.** [DERIVATION-K.md](analysis/cp-reg/derivation/DERIVATION-K.md), [the recorded parameter check](analysis/cp-reg/derivation/results/check-v07-point.jsonl), [LIVRAISON-HN.md](analysis/cp-reg/LIVRAISON-HN.md) and [the coherence review](analysis/cp-reg/COHERENCE-v0.7.md) explain the retained parameter pair and delivery profile. Extrapolation, proof composition, the unexplained gap of 1.3 to 1.8 between the analytic bound and simulation, the unqualified Q_B = 256 case and the simplified brake remain explicit limits. | — |
| **v0.7, 1 October 2026: architectural freeze.** [The changelog](spec/CHANGELOG-v0.7.md), [freeze criteria](qualification/CRITERES-GEL-v0.7.md) and [qualification requirements](qualification/EXIGENCES-QUALIFICATION-v0.7.md) document the decision. The public tag is `n-spec-v0.7-arch-freeze`. Nine criteria were assessed; four were met with reservations (3, 6, 7 and 9); the freeze does not erase earlier failures or confer mainnet qualification. Implementation work must follow the frozen architecture. | — |

## Work after the freeze

| Public evidence | Private work, not yet published |
|---|---|
| **Public changes after the freeze.** The public history through `30f356e` changes `README.md`, `SECURITY.md`, `app/APP-SPEC-v1-draft.md`, `docs/WHY-N.md` and `docs/WHY-N.fr.md`. The specification text is unchanged from the freeze tag. This comparison concerns the public repository only. A later amendment, dated 31 December 2026, changes the external-audit requirement in the qualification requirements and in WHY-N; the specification text is unchanged. | — |
| **Application draft.** [APP-SPEC v1](app/APP-SPEC-v1-draft.md), published on 6 October 2026, defines the M0-only application reading and marks reserved material. Its published status is draft: gate RA not passed, not normative for a network, no genesis authorisation. | — |
| **Node implementation.** This public n-spec extract contains specifications, models and tools; the historical public Core contains DMM. Neither supplies public evidence for completion of the N node. | The N node implementation is being developed privately and is not public. Implementation candidates are built and tested privately; none is qualified. |
| **Implementation and qualification work.** No public implementation dossier accompanies the work described in the adjoining column. Published model results must not be used as substitutes for node tests. | Private work covers implementation integration, application and storage behaviour, synchronisation, recovery, restart testing and operational preparation. These are areas of work, not a list of completed qualification gates. |
| **Explorer.** [The public Explorer README](https://github.com/bathron-network/bathron-explorer/blob/0e67ca7/README.md) identifies the historical DMM explorer. It is not evidence for an N explorer. | An N explorer is being developed privately. |
| **Private-network preparation.** No published campaign report establishes operation or completion of the proposed private network. | A private test network is being prepared. Preparation is not a completed network campaign. |

## Direction of travel

These are proposed stages and acceptance obligations, not dates or claims
that a stage has been reached. Current gate decisions belong in
[STATUS.md](STATUS.md).

| Public evidence | Private work, not yet published |
|---|---|
| **Private test network.** [Qualification requirements](qualification/EXIGENCES-QUALIFICATION-v0.7.md) call for real-client measurements and implementation checks, including recovery. They specify obligations, not evidence that a private campaign has run. | Private network testing is planned. External audit is required before any network carries value. Public testnet still presupposes acceptance of QR-1 to QR-9. |
| **Public testnet.** The [qualification requirements](qualification/EXIGENCES-QUALIFICATION-v0.7.md) state that public testnet presupposes acceptance of QR-1 to QR-9. Publication of a release is not itself proof of that acceptance. | The N node implementation and N explorer are intended for publication at public testnet. |
| **External audit — published requirement amended on 31 December 2026 by decision of the project owner.** The [qualification requirements](qualification/EXIGENCES-QUALIFICATION-v0.7.md) require an external audit before any BATHRON network carries value; it is no longer a condition for opening the public testnet. AI-model reviews and internal tests are not external audits. An external audit after public testnet cannot replace the acceptance of QR-1 to QR-9. | No external audit has been completed. |
| **Mainnet preparation and launch.** [N-SPEC v0.7](spec/N-SPEC-v0.7.md) and the [qualification requirements](qualification/EXIGENCES-QUALIFICATION-v0.7.md) explicitly distinguish architectural freeze from mainnet qualification. The application draft authorises no genesis. | Mainnet is conditional on qualification, a completed external audit, operational readiness and an explicit owner decision; no launch date is committed. |

## Reading the evidence

Read each report with its model, inputs, assumptions and recorded outcome.

- A bounded PASS is limited to the explored configuration.
- A mutation failure shows that a deliberately broken variant was detected.
- A witness establishes reachability, not a failure rate.
- INCOMPLETE never means PASS; NT means not tested.
- A numerical derivation does not establish its empirical assumptions.
- A published summary of private work is not a reproducible evidence package.

Use [STATUS.md](STATUS.md#how-to-verify) for the verification route.
Report exploitable findings privately under [SECURITY.md](SECURITY.md).
