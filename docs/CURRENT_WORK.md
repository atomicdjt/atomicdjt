# Current work and evidence index

## December 25, 2026 verification

GitHub records show **19 authored PRs merged across six external repositories** — 10 Grid Dynamics Rosetta, 3 Super Productivity, 2 OpenWorldRPGUnreal, 2 Home Assistant, 1 OpenClaw and 1 LanceDB. The [public contribution inventory](https://github.com/atomicdjt/AI-Project-Portfolio/blob/main/docs/professional-evidence/contributions.md) separates open proposals, closed unmerged work and attributed collaboration. Own-repository merges are excluded.

- **Accessibility:** [Home Assistant #55484](https://github.com/home-assistant/frontend/pull/55484) and [#57204](https://github.com/home-assistant/frontend/pull/57204) merged. The follow-up verified Chromium live-region text and keyboard behavior, with screen-reader speech outside that follow-up's testing scope.
- **Open proposals:** [DataFusion #28233](https://github.com/apache/datafusion/pull/28233), [Dask #12742](https://github.com/dask/dask/pull/12742), [scikit-learn #35380](https://github.com/scikit-learn/scikit-learn/pull/35380), [Anthropic C# #336](https://github.com/anthropics/anthropic-sdk-csharp/pull/336) and [Claude Agent SDK Python #1720](https://github.com/anthropics/claude-agent-sdk-python/pull/1720) remain open. Test results and limitations are recorded in the individual PRs. Fork CI does not establish upstream acceptance.
- **Technical writing:** [The Silent Failure Problem](../writing/the-silent-failure-problem.md) examines signed zero, SQL integer boundaries and sparse representations. The article is published on [Substack](https://davidturnerwrites.substack.com/p/the-silent-failure-problem-why-passing), [DEV](https://dev.to/atomicdjt/the-silent-failure-problem-why-passing-tests-is-not-proof-of-correctness-3jif) and [Medium](https://medium.com/@david-turner/the-silent-failure-problem-why-passing-tests-is-not-proof-of-correctness-6bda37e6c10e).

The dated records below preserve their original historical scope.

External merge record checked November 5, 2026; the dated October 23 work-in-review inventory below is retained as a **historical snapshot**, not as current PR status. Older project descriptions retain their repository-specific validation dates. This index connects David Turner's public software, accepted external contributions, technical writing, and current local development. Repository source and contribution records are authoritative for the linked claims. A public source repository, a released package, and a deployed demonstration describe different stages of delivery.

## Research and scientific computing

- [Project SYNAPSE](https://github.com/atomicdjt/project-synapse-research) — Frozen synthetic foraging studies, results and audit tools. The agent retains engineered components and the findings concern simulation.
- [Allen Neuropixels peer-history preprint](https://github.com/atomicdjt/allen-neuropixels-peer-history) — Manuscript, statistical audit and replay materials for an analysis of five selected animals. The preprint has not been peer reviewed or accepted by a journal.
- [DYNAMOS / SRMTH numerical audit](https://github.com/atomicdjt/dynamos-srmth-audit) — Public technical note with a separate reconstruction and fixed-seed comparison. The original supplied snapshot is excluded and the note has not been independently peer reviewed.
- [Autonomous Computational Discovery Lab](https://github.com/atomicdjt/autonomous-computational-discovery-lab) — Local computational workbench with provenance and replay bundles. Numerical checks do not establish experimental accuracy.

The [professional evidence inventory](https://github.com/atomicdjt/AI-Project-Portfolio/blob/main/docs/professional-evidence/contributions.md) also records the SciPy, AnyIO and Claude Agent SDK issue reports. These are open reports.

## Start here: external evidence and published work

1. **[16 externally merged authored pull requests](../writing/external-validation-upstream-review.md):** ten Rosetta, three Super Productivity, one OpenClaw, and two OpenWorldRPGUnreal. Rechecked November 5, 2026; own-repository merges are excluded.
2. **[ResearchOps Community publication](https://medium.com/researchops-community/when-research-evidence-stops-surviving-product-decisions-183579089904?postPublishedType=approve-in-publication):** an article accepted and published on Medium on October 19, 2026.
3. **[AgentMeasure contribution](../writing/agentmeasure-inference-boundary.md):** public attribution in DR-005 and an included synthetic conformance fixture.
4. **[Trajectory Fidelity Bridge](https://github.com/atomicdjt/trajectory-fidelity-bridge):** an owned, published Python tool with explicit transformation and loss boundaries.
5. **[Portfolio Hub](https://ai-project-portfolio-portfolio-hub.vercel.app/):** working applications, source links, and review paths.

## Verified external developments (October 29–November 5, 2026)

- **Merged:** [OpenClaw #187880](https://github.com/openclaw/openclaw/pull/187880), plus [Rosetta #377](https://github.com/griddynamics/rosetta/pull/377), [#378](https://github.com/griddynamics/rosetta/pull/378), and [#379](https://github.com/griddynamics/rosetta/pull/379). Each belongs to the 16 authored external merges enumerated in the linked record.
- **November 5 addition to the count:** [Super Productivity #11273](https://github.com/super-productivity/super-productivity/pull/11273) merged after the November 4 status check; see the [case study](../writing/super-productivity-weekday-api-case-study.md).
- **Open on the November 5 check, not counted as merges:** [Home Assistant #55484](https://github.com/home-assistant/frontend/pull/55484) and [Bitwarden #24289](https://github.com/bitwarden/clients/pull/24289). Review and CI status must be verified at the specific PR head before claiming readiness.
- **External collaboration (not authored):** [Rosetta #397](https://github.com/griddynamics/rosetta/pull/397) was authored by `xyrolle`; my role is linked review correspondence on the publishing-path follow-on to #379.
- **Updated technical proof:** [OpenClaw Workboard scheduling case study](../writing/openclaw-workboard-owner-capacity-case-study.md).

## Recent verified work (October 16–23, 2026)

The examples below summarize significant publication and repository work in this UTC window. Each claim links to the relevant publisher, merged PR, or verification record.

- **ResearchOps publication:** [When Research Evidence Stops Surviving Product Decisions](https://medium.com/researchops-community/when-research-evidence-stops-surviving-product-decisions-183579089904?postPublishedType=approve-in-publication) was accepted and published by the ResearchOps Community on Medium on October 19.
- **CrewAI reliability work:** profile-repository PRs [#40](https://github.com/atomicdjt/atomicdjt/pull/40), [#41](https://github.com/atomicdjt/atomicdjt/pull/41), and [#42](https://github.com/atomicdjt/atomicdjt/pull/42), plus recovery-fixture [#1](https://github.com/atomicdjt/crewai-stripe-recovery-fixture/pull/1) and [#2](https://github.com/atomicdjt/crewai-stripe-recovery-fixture/pull/2), add a CrewAI-version-pinned dispatch harness, fault-injected HTTP/SQLite tests, recovery ownership, and evidence safeguards. Fixture #1 reports 20/20 deterministic tests passing on its final head. The independent Patient Agent run cited in that PR was on an earlier pinned head. This work is not an upstream CrewAI patch, a live Stripe test, or an exactly-once guarantee.
- **External repository acceptance:** [Rosetta #359](https://github.com/griddynamics/rosetta/pull/359) merged after maintainer review and is part of the pre-October-23 nine-PR Rosetta/super-productivity record, now superseded by the verified 16-external-merge record above. [OpenWorldRPG #252](https://github.com/TateParker/OpenWorldRPGUnreal/pull/252) and [#253](https://github.com/TateParker/OpenWorldRPGUnreal/pull/253) were separately merged in a collaborator's repository. #252 reports a UE 5.8.4 build and three focused tests; the PR records the remaining test limits.
- **Other merged repository work:** [Validation Ledger #49](https://github.com/atomicdjt/validation-ledger/pull/49) resolved the production DOMPurify advisory set; [Trajectory Fidelity Bridge #46](https://github.com/atomicdjt/trajectory-fidelity-bridge/pull/46) removed an obsolete Ruff suppression; [QuoteForge #33](https://github.com/atomicdjt/quoteforge-local/pull/33) and [#37](https://github.com/atomicdjt/quoteforge-local/pull/37) addressed dependency and Node 22 type compatibility; [Cosmic Atlas #9](https://github.com/atomicdjt/cosmic-atlas-scientific/pull/9) added a source-backed reviewer guide. Profile and portfolio PRs #39–46 and #169–173 refreshed evidence, attribution, and reviewer navigation.

## Attribution corrections and pending third-party work

**Verified 20 October 2026:** The [canonical attribution/disposition register](https://github.com/atomicdjt/AI-Project-Portfolio/blob/main/docs/discovery/external-corroboration.md#attribution-and-disposition-reconciliation--verified-20-october-2026) separates credited work from proposals, independent reports, and other people's results.

- **Not my publication, sign-off, or test run:** the [SCITT/Zenodo report](https://github.com/atomicdjt/AI-Project-Portfolio/issues/144) does not establish my authorship or independent final verification. The October report sign-off and reported digests were supplied by `babyblueviper1`, who also owns the [Vaara #590](https://github.com/vaaraio/vaara/issues/590) conformance result. The separate [delete-the-rule conformance test](https://github.com/babyblueviper1/invinoveritas/commit/be141e8d501d61486fb7a363bee507312ef61162) credits `Rul1an`, not me.
- **Not merged or adopted:** [OpenClaw #125740](https://github.com/openclaw/openclaw/pull/125740) closed without merge; [AgentCI #121](https://github.com/jinngimk-lang/agentci/issues/121) remains `UNVERIFIED / reproducible-candidate`. Neither is counted as a merged external contribution.
- **Directory submissions still open:** [LocalFirstWeb #102](https://github.com/mylofi/localfirstweb.dev/pull/102), [Awesome BYOK #12](https://github.com/yatsyk/awesome-byok-apps/pull/12), and [Awesome Browser-Based Tools #7](https://github.com/ZihangDong/awesome-browser-based-tools/pull/7) are unmerged PRs, not published listings or evidence of usage.
- **Retained legitimate credits:** 15 verified `atomicdjt`-authored external merged PRs as of November 4, including the newly accepted Rosetta and OpenClaw changes, and the expressly attributed [AgentMeasure reviewer/fixture contribution](../writing/agentmeasure-inference-boundary.md); no authorship of its entire specification or claim of broader adoption.

## Maintained systems

| Work | Source / public surface | Scope and current delivery state |
| --- | --- | --- |
| Trajectory Fidelity Bridge | [Source](https://github.com/atomicdjt/trajectory-fidelity-bridge) · [PyPI](https://pypi.org/project/atomicdjt-trajectory-fidelity-bridge/) | Claude Code JSONL to ATIF v1.7, fidelity accounting, heuristic redaction, and historical observability projection. Interchange does not provide native session resumption. |
| Validation Ledger | [Source](https://github.com/atomicdjt/validation-ledger) · [Demo](https://validation-ledger.vercel.app/) | Local decision governance linking sources, evidence, claims, counterevidence, hypotheses, and decisions. Scores are inspectable heuristics. |
| WeaveStudio | [Source](https://github.com/atomicdjt/weavestudio) · [Demo](https://weavestudio-nine.vercel.app/) | Local workflow composition, source lineage, human review, snapshots, and portable handoffs. Public source is proprietary and provided for evaluation. |
| BuildWorld AI | [Source](https://github.com/atomicdjt/buildworld-ai) · [Demo](https://buildworld-ai-v01-improvements.vercel.app/) | Deterministic graph simulation, cascades, sensitivity, and scenario reports under declared heuristic models. Source visibility uses a portfolio license. |
| Cosmic Atlas Scientific | [Source](https://github.com/atomicdjt/cosmic-atlas-scientific) · [Tagged releases](https://github.com/atomicdjt/cosmic-atlas-scientific/releases) | Main contains v6 scientific-engine work: JPL Horizons/DE441 states, propagation, Lambert exploration, and local HEALPix catalogs. The latest formal release remains v5.1.0. |
| AI Project Portfolio | [Source](https://github.com/atomicdjt/AI-Project-Portfolio) · [Project index](https://github.com/atomicdjt/AI-Project-Portfolio/blob/main/docs/PROJECT_INDEX.md) | Eleven configured application workspaces plus supporting case studies and legacy artifacts. The index distinguishes source authority, local services, and deployment boundaries. |
| QuoteForge Local | [Public demonstration](https://quoteforge-local.vercel.app/) | Commercial quote-calculator package with private authoritative source. Packaging and availability do not establish purchases or revenue. |

## Breadth inside the portfolio

The monorepo's configured applications are Portfolio Hub, Astra, Nexus Play, LayerForge Studio, ProcessHarbor, FocusForge, VariantVision Pro, RedactReady Pro, the BuildWorld review copy, RedactReady, and ScamShield AI. BuildWorld's standalone repository is authoritative. Astra and Nexus Play have local service requirements.

Supporting work includes GardenGrid, Mnemosyne, Amino Acid Research Workbench, HearthLink, AI Knowledge Operations Toolkit, Ecology of Consciousness, IHOS, and FrameEcho. Their [project index](https://github.com/atomicdjt/AI-Project-Portfolio/blob/main/docs/PROJECT_INDEX.md) and [deployment map](https://github.com/atomicdjt/AI-Project-Portfolio/blob/main/docs/deployment-and-previews.md) describe which are maintained applications, research frameworks, concepts, manual deployments, or preserved static demos.

## Work in review

**Historical status snapshot from October 23, 2026, not an active queue.** Some listed PRs have since merged (including Validation Ledger #38, TFB #43/#44, WeaveStudio #65/#67, QuoteForge #38, and Portfolio #175), and WeaveStudio #64 closed without merge. Re-open each linked PR to determine its actual status before acting. The bullets below retain what was in review at that earlier checkpoint:

- [CrewAI recovery fixture #3](https://github.com/atomicdjt/crewai-stripe-recovery-fixture/pull/3) — credential-gated Stripe test-mode smoke; live test workflow was skipped because no test secret was configured.
- [Validation Ledger #51](https://github.com/atomicdjt/validation-ledger/pull/51) — development-dependency advisory follow-up; [#47](https://github.com/atomicdjt/validation-ledger/pull/47) — reproducible governance review docs; [#38](https://github.com/atomicdjt/validation-ledger/pull/38) — mixed-evidence demo seed.
- [Trajectory Fidelity Bridge #44](https://github.com/atomicdjt/trajectory-fidelity-bridge/pull/44) — independent converter-review path; [#43](https://github.com/atomicdjt/trajectory-fidelity-bridge/pull/43) — test-only Claude tool-result null/error boundary coverage.
- [WeaveStudio #67](https://github.com/atomicdjt/weavestudio/pull/67) — reviewer workflow docs; [#65](https://github.com/atomicdjt/weavestudio/pull/65) — workspace/deliverable safety changes; [#64](https://github.com/atomicdjt/weavestudio/pull/64) — approval-content attestations.
- [QuoteForge Local #38](https://github.com/atomicdjt/quoteforge-local/pull/38) — purchase/delivery audit and buyer-prospect research; it does not report a completed real purchase or paid order.
- [AI Project Portfolio #175](https://github.com/atomicdjt/AI-Project-Portfolio/pull/175) — added the ResearchOps article to the portfolio writing section. It subsequently merged on October 25, 2026.

These entries describe the historical review state. Several changes subsequently merged. The separate [directory submissions](#attribution-corrections-and-pending-third-party-work) remain unmerged and are tracked above.

## Current local development

These are ongoing local projects whose source has not been published to my GitHub account. The summaries are development status, with no public release or independent reproduction claim.

| Work | Current scope |
| --- | --- |
| Aether Browser | An Electron desktop browser prototype exploring browsing, agent execution, permission boundaries, and workflow tools. |
| RMA Relay | A warranty and service-resolution prototype exploring how voice-agent claims can be checked against evidence before becoming recorded facts. Live service success is a separate validation step. |
| Synchronizing-automata research note | A revised finite computational study with recorded results for 203 parameter values. It does not prove the general conjecture; no public preprint identifier is available at this check. |

## Writing and contribution boundaries

The [profile writing directory](../writing/) is the canonical source for GitHub-hosted technical articles. [When Research Evidence Stops Surviving Product Decisions](https://medium.com/researchops-community/when-research-evidence-stops-surviving-product-decisions-183579089904?postPublishedType=approve-in-publication) was accepted and published in the ResearchOps Community on Medium on October 19, 2026; this index links to the publisher's canonical page rather than duplicating the article. Public forks retain upstream branding and serve contribution work; they are not presented as original systems. Private correspondence and editorial invitations are not used as public endorsements. Broader writing and research drafts remain separate from accepted publications.

This is an AI-assisted body of work. I direct requirements, scope, acceptance criteria, verification expectations, and public claims, and take responsibility for the material I publish.
