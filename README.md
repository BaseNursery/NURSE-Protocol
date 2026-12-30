# BaseNursery / NURSE

## Bridging Crypto Into the Real World

BaseNursery LLC is developing **NURSE**, a bonding-curve-funded, milestone-based project execution protocol designed to coordinate Planning, Provider Work, independent Verify, compensation, progression, and Project completion.

**Current stage:** Active development / local Base fork validation  
**Next validation environment:** Base Sepolia testnet  
**Organization:** BaseNursery LLC, Washington State

---

## What NURSE Does

NURSE provides a structured lifecycle for turning a Parent's Project requirements into accountable, verifiable Project progression. Its objective is to connect blockchain-based funding with organized work, independent verification, and deterministic settlement.

### Project Lifecycle

Parent Roadmap
      ↓
Planning
      ↓
MilestoneMap
      ↓
Provider Work
      ↓
Independent Verify
      ↓
Milestone Progression
      ↓
MilestoneMapCompleted
      ↓
Graduation Eligibility
      ↓
Atomic Graduation / Uniswap Liquidity
      ↓
Graduated Project


### Core Principles

- **Projects are persistent.**
- **Provider failure does not equal Project failure.**
- **VerifyFAIL does not equal Project failure.**
- **Objective rules take precedence over human discretion.**

The goal is not protocol activity for its own sake. The goal is for Projects to complete the work they were created to accomplish.

### Provider Tools and Project Files

NURSE does not require Providers to use a particular development repository or tool. Repositories are optional Provider tools, **not prerequisites for Project execution or verification**.

Blaze provides Project file infrastructure and file-tree access. Provider work products and supporting evidence may be managed through the designated file environment. **NURSE remains authoritative for Project state, verification outcomes, authorization, and financial settlement.** File storage and optional tools do not independently authorize protocol transitions.

---

## Current Development Evidence

NURSE has undergone **five successive Founder-directed Project rehearsals** using the BaseNursery website and a **local Base fork**. The first three were reported as complete lifecycles through Graduation. TaskNest and FileNest were successive later rehearsals; calling them Runs 4 and 5 is a chronological inference rather than an explicit record label.

### Earlier Rehearsals: Runs 1–3

- **Run 1** established full-lifecycle execution while revealing manual progression, long waits, and reconciliation challenges.
- **Run 2** improved progression and reconciliation while identifying remaining Provider Registry-related delays.
- **Run 3** introduced **Atomic Progression** and was reported to complete the lifecycle through Graduation without corrective maintenance during the run. Registry-related delay was reduced to approximately **7–10 seconds under tested conditions**.

### FileNest: Project Completed and Graduated

FileNest completed **all four Project Milestones** and successfully executed Atomic Graduation on the local Base fork. A retained successful transaction receipt and Graduation event support the outcome, including simulated liquidity pairing and LP-token locking.

The rehearsal revealed workflow issues involving Work bidding visibility, evidence references, folder submission, and Verifier retrieval. Subsequent development addressed file access, integrity checks, and selective downloads using Blaze-backed Project file infrastructure.


### TaskNest: Project Completed, Graduation Intentionally Deferred

TaskNest completed **all four Project Milestones** on the local Base fork. The Founder deliberately chose **not** to provide additional Bonding Curve funding for Graduation. Project work was complete; the remaining Graduation condition was the required Curve Liquidity threshold. The Founder reports that the curve could be funded later to satisfy that condition.

TaskNest illustrates the distinction between **verified Project completion** and **liquidity-dependent Graduation eligibility**. It should not be characterized as failed or stalled. **Graduation was not executed** during this rehearsal.

The rehearsal also identified improvements needed in Planning discovery, funding-status messaging, and transaction preparation.

### Additional Engineering and Validation

Development records describe Atomic Progression, credit-only Provider compensation with separate `CLAIM`, protected asset conversion, shared Provider Registry integration, and Graduation safeguards.

A historical validation record reports **358 passing Foundry tests** and **23 passing pinned-fork tests** at its recorded revision. These figures do not certify later uncommitted changes or the current worktree.

All rehearsals described here occurred on a **local Base fork**, not public Base Sepolia. They are not an independent security audit, and retained evidence does not establish that every failure or recovery path was exercised end to end in each manual run.

---

## Bonding Curve and Project Funding

NURSE incorporates a bonding-curve mechanism designed to support Project Token purchases and sales, Project funding, Protocol funding, and progression toward Graduation.

The documented model aims to:

- Maintain deterministic pricing and integer rounding.
- Preserve required Curve Liquidity and reserve-solvency invariants.
- Keep Project funding separate from Protocol funding and Curve Liquidity.
- Prevent complete Bonding Curve Allocation exhaustion through finite purchases.
- Support Graduation before Allocation exhaustion.

The Bonding Curve supports the Project lifecycle; it does not independently define Project success.

---

## Graduation

Graduation eligibility requires:

- `MilestoneMapCompleted`; and
- Curve Liquidity of at least **50 ETH**.

Eligibility and Atomic Graduation execution are separate protocol conditions. Successful Atomic Graduation establishes the Project's Uniswap liquidity position and transitions the Project to the terminal `Graduated` state. The resulting LP position is designed to be permanently locked under protocol requirements.

Graduation does not guarantee token value, financial returns, or future market liquidity.

---

## Security and Independent Review

Security, deterministic execution, and protection of Project funds are central to NURSE's engineering process. Documented practices include:

- Specification-driven requirements and explicit authorization boundaries.
- Automated contract tests and local-fork lifecycle rehearsals.
- Mathematical and accounting invariants.
- Failure-recovery and lifecycle-composition analysis.
- Threat modeling and security requirements.
- Contract interface, deployment, and implementation review records.
- Emergency-control and permanent-liquidity-lock requirements.

NURSE is preparing for controlled **Base Sepolia validation** and pursuing independent smart-contract security review.

**No formal third-party smart-contract audit has been completed.** Internal tests and reviews do not eliminate implementation, economic, or operational risks. Production deployment remains subject to appropriate technical qualification and independent security assessment.

---

## BaseNursery Markets / AMM-PRO

BaseNursery LLC is also developing **AMM-PRO**, an independent multichain trading workstation distinct from NURSE.

Development includes multichain market discovery, customizable Trading Spaces, Asset Focus synchronization, analytical-tool integration, wallet-connected interfaces, and Uniswap-connected quoting. Authenticated, read-only Uniswap quotes have been demonstrated locally.

**Live trading execution remains disabled.** AMM-PRO's provider integrations and commercial roadmap remain separate from NURSE's Project lifecycle and protocol authority.

---

## Development History

A historical repository analysis beginning **September 27, 2026** recorded:

| Category | Recorded quantity |
|---|---:|
| Repository commits | 764 |
| Smart-contract source | ~6,500 lines |
| Smart-contract tests | ~10,600 lines |
| Fork tests | ~500 lines |
| Application source | ~48,000 lines |
| Application tests | ~43,000 lines |
| Technical documentation | ~150,000 words across 114 documents |

These are historical snapshot figures, not continuously updated metrics.

### Development Methodology

Development is **Founder-led, specification-driven, and heavily AI-assisted**. AI is an engineering and research tool; protocol requirements, architecture, technical decisions, review, testing, and acceptance remain Founder responsibilities. AI assistance does not replace independent security review.

---

## Current Development Priorities

1. NURSE technical and production qualification.
2. Controlled Base Sepolia deployment and validation.
3. Independent smart-contract security review.
4. Provider file access through Blaze and optional Provider-tool integration.
5. NURSE-to-Uniswap economic lifecycle qualification.
6. AMM-PRO provider and analytical-tool integration.
7. Security and reliability hardening.
8. Eventual Base mainnet readiness.

No public production launch date has been committed. Optional Provider repositories are not a NURSE launch dependency.

---

## Documentation

NURSE is supported by protocol specifications, mathematical requirements, implementation records, testing evidence, and security documentation. Key documents include:

- `CORE_PROTOCOL_RULES.md`
- `CANONICAL_STATE_DICTIONARY.md`
- `STATE_MACHINE_V2.md`
- `PROTOCOL_SPECIFICATION_V4.md`
- `BONDING_CURVE_MATHEMATICAL_SPECIFICATION_V1.md`
- `BONDING_CURVE_SPECIFICATIONS.md`
- `ECONOMIC_SPECIFICATION_V3.md`
- `CONTRACT_REQUIREMENTS_V4.md`
- `TRACEABILITY_MATRIX_V3.md`
- `THREAT_MODEL.md`

Historical and superseded research artifacts are retained as development records. Canonical protocol documents, rather than this public summary, govern protocol behavior.

---

## Project Status

| Item | Status |
|---|---|
| NURSE | Active development / local Base fork validation |
| Next network | Base Sepolia testnet |
| Independent security review | Being pursued |
| Formal third-party audit | Not yet completed |
| Production mainnet | Not deployed |
| Organization | BaseNursery LLC, Washington State, United States |

BaseNursery LLC is a registered Washington State limited liability company. NURSE is not represented as production-ready or independently audited.

---

## Mission

BaseNursery exists to help transform Project visions into completed Projects through structured, accountable, and verifiable development.

NURSE provides the protocol framework for coordinating Project funding, Provider Work, independent verification, and milestone progression. Our objective is to connect decentralized financial participation with meaningful real-world Project execution.

**BaseNursery LLC**  
*Bridging Crypto Into the Real World.*
