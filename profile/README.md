# Mettle Forge Lab

Mettle Forge Lab is Porter Winston's workshop for building and inspecting work with AI. Here you can read the instructions behind a Lens, run a text-processing example, or trace a published work to its source.

## Visit the workshop

- [Mettle Forge Lab](https://mettleforgelab.com/) — try a tool, read a book, or bring a project to the workshop.
- [Living Atlas](https://mettleforgelab.com/living-atlas/) — choose a place on the map and trace its connections to pages, files, and references outside the Lab.
- [GitHub Companion](https://mettleforgelab.com/companions/read/github/) — read the guide to these repositories or save it for your own chatbot.

## Inspect a source

- [The five Lenses](https://github.com/MettleForgeLab/mfl-lenses) is the maintained collection of instructions. [The book's source snapshots](https://github.com/MettleForgeLab/bht-open-materials) preserve the editions associated with *Now You Can Do Big Hard Things*.
- [Companion Method v1.0.0](https://github.com/MettleForgeLab/mfl-companion-method/releases/tag/v1.0.0) includes the three-part presentation method and a worked example.
- [Beehive Alpha 1](https://github.com/MettleForgeLab/beehive/releases/tag/beehive-alpha1-007) includes the workshop source, the bee-informed prototype, and a starter for building your own perspective.

## The Stack

**Layered architectures for governable language systems.**

Mettle Forge Lab develops systems where constitutional constraints, switching logic, scalar regulation, runtime packaging, and deterministic tooling are separated by design.

The emphasis is **structural clarity over feature accumulation**.

The [bounded AI stack architecture](https://github.com/MettleForgeLab/bounded-ai-stack-architecture) describes the design. For implementation and test evidence, follow the individual components.

```text
ForgeEcosystem
↓
ConditionalBoundedness
↓
ARIA-Regulation-Layer
↓
BoundedRuntime
↓
DADI-Engine / DataDiddler
↓
LaForge Execution Stack
```

---

## Governance Stack (Upstream)

### ForgeEcosystem  
**Constitutional layer**

Defines invariants, membranes, governance constraints, and escalation discipline.  
Sets non-overrideable boundaries for all downstream systems.

---

### ConditionalBoundedness  
**Switching control layer**

Defines contraction and expansion logic under constitutional constraints.  
Does not define invariants or execution mechanics.

---

### ARIA-Regulation-Layer  
**Scalar regulation layer**

Defines:

- Event membrane enforcement  
- Configuration freeze boundaries  
- Deterministic telemetry classification  
- Governance escalation ladder  
- Multi-model consistency envelope  

Implements regulation contracts without redefining constitutional or switching logic.

---

### BoundedRuntime  
**Runtime packaging layer**

Provides portable KBIN artifacts implementing upstream governance and scalar regulation constraints.

Introduces no new invariants.

---

### DADI-Engine  
**Deterministic substrate layer**

Defines canonical artifact execution, toolchain constraint enforcement, fail-closed execution, and commit discipline.

---

### DataDiddler

The [eight-stage runtime](https://github.com/MettleForgeLab/text-to-artifact-runtime) ran on the public invoice and meeting fixtures. It recorded source hashes and text anchors, applied rule-based triage, and produced a schema-checked dataset and a status record for each stage. The bundled tagger writes empty entity, event, claim, and edge files.

The [six-stage kernel](https://github.com/MettleForgeLab/text-pipeline-orchestrator) orchestrates tools supplied in a mapping. The [standalone separator example](https://github.com/MettleForgeLab/pipeline-separator-contract-reference) checks for two input files and writes a status row. It uses a different command-line interface from the kernel's mapped separator.

DataDiddler operates independently of the governance and switching layers.

---

## LaForge Execution Stack (Downstream)

### laforge-substrate  
Hardware and container substrate for node bring-up.

---

### laforge-model-serving  
Stable A/B model endpoint exposure layer.

---

### forgeos-mechanisms  
Content-free control mechanisms and deterministic contract surfaces.

---

### forge-domains  
Declarative role, domain, ritual, and atlas bundles.

---

### chest-engine  
Runtime orchestration layer:

- Dual-model execution  
- Event membrane enforcement  
- Deterministic commit artifacts  
- Replay interface  

---

### weave-observer-ui  
Read-only visualization layer for replay inspection and observability.

---

### laforge-ops-verification  
Verification and certification layer:

- Deterministic replay enforcement  
- Compatibility matrix validation  
- Node certification  
- Governance escalation binding  

---

## Determinism Model

### Deterministic

- Routing decisions  
- Gating parameters  
- Configuration snapshots  
- Commit artifacts  
- Replay proofs  

### Not Deterministic

- Token sampling  

Governance applies to the control plane, not stochastic output.

---

## Design Posture

This organization is:

- Layered  
- Contract-first  
- Replay-verifiable  
- Audit-oriented  
- Local-first  

It is not:

- A monolith  
- A cloud abstraction  
- A personality stack  
- A feature funnel  

---

Governance defines.  
Control constrains.  
Regulation enforces envelopes.  
Runtime packages.  
Substrate executes.  
Mechanisms compute.  
Domains declare.  
Chest orchestrates.  
UI observes.  
Ops verifies.
