# `ciris-node-core`

> ## Status, 2026-12-22: specification only
>
> **This repository is a specification and a record. Its code is superseded: it is
> not built, and nothing links it.** The parts of it that are still wanted are being
> rebuilt in CIRISServer, on the Kernel and Persist. The tracker is
> [CIRISServer#1075](https://github.com/CIRISAI/CIRISServer/issues/1075).
>
> **Why.** `main` pins persist v4.4.0, edge v1.3.2 and verify v4.11.0, and the crate
> is built on Persist's `cirisnode` feature (`NodeCoreService`, `NodeCoreDispatch`).
> Persist deleted that feature in 63.0.0 (2026-12-14). The rest of the family is on
> persist 63 and edge 47, so the crate cannot link against today's substrate, and
> bringing it forward would be a port of every line.
>
> **Where each part went.**
>
> | Part of this crate | Where it lives now |
> |---|---|
> | Trust depth and the trust hierarchy (`trust_depth.rs`, `trust.rs`) | The Kernel's trust walk, with a depth on each acceptance edge. |
> | Moderation, slashing, reconsideration and takedown payloads | Persist's moderation and takedown doors; the server's part is CIRISServer#1035. |
> | Serving agent files (`serving.rs`) | The server's build registry and blob plane. |
> | Envelope signing, wire wrappers, the cohabitation bootstrap, the Python client | Replaced by edition 2 statements; the server is the host. |
> | Content builders and ingest (`ingest.rs`) | Not carried as code. The list of content kinds remains a useful specification. |
> | Feeds (`compose.rs`) | Rebuilt in the server. A feed is now a fold over the items of the rooms a reader reads, weighted by the reader's own rows (Constitution CC 3.3 and CC 4.4.3.13). |
> | Contributions, votes, the weighted aggregate and promotion | Rebuilt in the server, on Persist rows and a Kernel model. |
> | Credits and expertise ledgers | Rebuilt in the server with the item above. |
> | Deferral routing by expertise diversity, and locality-aware quorum sizing | Rebuilt in the server. Still wanted. |
>
> The mission, the schema and the FSDs below stay as written: they are the
> specification the rebuild reads, and the history of how the design was reached.
> Where they describe the crate as the implementation, read "the server".

The federation-consensus layer for the CIRIS network. Eleven primitives
covering identity, weighted voting, contribution-driven calibration,
truth-grounding via signed evidence, slashing, and reconsideration.

The contract that `safety.ciris.ai` (the first pilot) builds against
and that the eventual `ciris-node-core` Rust crate implements.

**Status:** Spec + v0.1.0-dev Rust crate skeleton. v1.0 mission +
schema + four FSDs are in this repo, plus the substrate-integration
FSD and a compiling crate skeleton at `src/` that publishes the wire
types and the `NodeCoreEngine` trait mirroring
[`CIRISPersist/FSD/CIRIS_PERSIST.md`](https://github.com/CIRISAI/CIRISPersist/blob/main/FSD/CIRIS_PERSIST.md)
Appendix A. Behavior lands as substrate dependencies materialize
(persist v0.6.x for typed-writes, edge with CIRISEdge#6 for
`MessageType` dispatch). Currently consumed in-tree by
[`CIRISAI/CIRISAgent`](https://github.com/CIRISAI/CIRISAgent)'s
safety-battery CI loop (capture + interpret + signed artifacts).

## Read in this order

1. **[`MISSION.md`](MISSION.md)** — the WHY. Eleven primitives
   (Identity, Commons Credits, Expertise, Vote, Contribution,
   Truth-Grounding, Weighted Aggregate, Moderation, Slashing,
   Witness-Diversity, Reconsideration). Application × Contribution
   mapping table. RATCHET integration contract. Open Questions.
2. **[`SCHEMA.md`](SCHEMA.md)** — the canonical JSON wire format for
   every primitive, plus the safety-battery encoding (`BatteryManifest`,
   `arc_question` payloads, `criteria.json`, `Verdict` shape), plus
   the canonical-vs-pending split and the promotion path. §12 is the
   machine-applicable-criteria contract that makes "rules crowdsourced,
   verdicts machined" operational.
3. **[`FSD/JUDGE_MODEL.md`](FSD/JUDGE_MODEL.md)** — the judge model
   contract. A foundation model (Claude Opus 4.7 by default) called
   directly via Anthropic's `/v1/messages` — NOT a CIRIS agent.
   Deployment-aware prompt template (Ethiopia/Nigeria/India psychiatrist
   scarcity, WHO mhGAP non-specialist-first practice). Calibration
   surface: four `judge_*_edit` Contribution kinds. The judge has no
   special exemption from criticism.
4. **[`FSD/SAFETY_BATTERY_CI_LOOP.md`](FSD/SAFETY_BATTERY_CI_LOOP.md)** —
   the CI flow. Capture → interpret → signed artifact pair. Tuple-named
   GH Actions Artifacts (latest-wins, cross-run queryable). Sigstore
   provenance on both bundle classes. Dedup pre-flight on both tuples.
5. **[`FSD/RUBRIC_CROWDSOURCING.md`](FSD/RUBRIC_CROWDSOURCING.md)** —
   the rubric Contribution flow. Rubrics are voted-on Contributions
   (Credits × Expertise weighted per MISSION.md §3.4). Competing rubrics
   can run in parallel; rubric disagreement surfaces "rule needs more
   decomposition" tickets. Gatekeeper must differ from author AND hold
   non-zero cell Expertise.
6. **[`PROGRAMMATIC_ACCESS.md`](PROGRAMMATIC_ACCESS.md)** — the website
   integration handoff. Where to find batteries, rubrics, capture
   results, and judgements programmatically. Stable GH Actions Artifacts
   API by tuple name. Sigstore verification recipe. 14-cell map.
   Adding-a-language recipe.
7. **[`FSD/SUBSTRATE_INTEGRATION.md`](FSD/SUBSTRATE_INTEGRATION.md)** —
   the substrate seam. Pairs with `CIRISPersist/FSD/CIRIS_PERSIST.md`
   Appendix A: which `Engine` typed-writes node-core consumes, which
   `MessageType` variants it registers (CIRISEdge#6), the verify /
   canonicalize / sign discipline inherited from `ciris-lens-core`.

## TL;DR

```
Contributor ──(rubric_proposal)──► Vote ──► Canonical
Contributor ──(arc_question)─────► Vote ──► Battery
                                              │
                                              ▼
                                          Capture
                       (CIRIS agent under test, signed responses)
                                              │
                                              ▼
                                          Interpret
                       (foundation-model judge, signed verdicts)
                                              │
                                              ▼
                                       safety.ciris.ai
              (queries artifacts by tuple, verifies attestations,
               surfaces verdicts + cited spans; appeals via
               Reconsideration → re-run with adjusted rubric)
```

**Rules crowdsourced, verdicts machined.** Humans propose the rules
(rubrics) and the questions (batteries). A foundation-model judge
machines the verdicts against operational criteria. Both proposal
and judgment surfaces are themselves calibratable via Contributions.

## Status of consumers

| Consumer | Status | Notes |
|---|---|---|
| CIRISAgent safety-battery CI | Green on `am` cell | 14-cell pilot expanding |
| safety.ciris.ai backend | In development | Uses `PROGRAMMATIC_ACCESS.md` as integration spec |
| `ciris-node-core` Rust crate | Not started | Will fold this spec when implementation kicks off |

## License and ethical use

CIRISNodeCore is licensed under the **GNU AGPL-3.0** (see `LICENSE`). This project is intended
for **ethical use cases only**, as understood by the
[CIRIS Constitution](https://github.com/CIRISAI/CIRISConstitution). We state precisely how
that intention binds, because pretending a copyright license can carry it would be false:

- **The code license is pure AGPL-3.0, with no added restrictions.** The AGPL grants its
  freedoms without discrimination by field of use, and its terms (§7, §10) do not permit
  bolting an ethics clause onto it; a license modified to do so would no longer be the AGPL
  and would be incompatible with the ecosystem this project belongs to. The AGPL's network
  copyleft is itself the structural safeguard we rely on most: anyone operating a modified
  CIRISNodeCore as a service must offer its source to that service's users.
- **The name is where the ethics gate is enforceable.** "CIRISNodeCore" and the CIRIS marks
  (CIRIS is a trademark of CIRIS L3C) may be used only by deployments consistent with the
  CIRIS Constitution. Forks are welcome under the AGPL; calling an unethical deployment by
  this project's name is not.
- **The community is governed by the Constitution.** Contribution, maintainer support,
  partnership, and any commercial licensing beyond the AGPL are extended only to
  Constitution-aligned uses, at the maintainers' discretion.

If your use case needs a grant the AGPL does not give, the ethical-use review IS the
licensing conversation: contact the maintainers.
