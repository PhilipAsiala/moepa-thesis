# Chapter 7. Systems Governance, Sovereign Infrastructure, and Deployment Patterns

Working chapter. The argument, the eight-chapter outline, and the commitment function remain in [draft/thesis.md](../draft/thesis.md). This file develops outline §§7.1–7.5. It does not replace the prospectus. Where this chapter and the prospectus differ, the prospectus governs.

Sovereignty contrasts in this chapter name architectural patterns: a lakehouse export of rows, a vendor runtime, a commercial policy API. They do not name a vendor.

## 7.1 Sovereignty of Cognitive History, and Owned versus Rented Gates

Possession of raw tables is not data sovereignty. Sovereignty is the ability to recover, on infrastructure the organization controls, the epistemic claims, the lineage of each admitted assertion, and the praxeological and axiological rules that governed commitment.

MOEPA records in an open Iceberg ledger provide that recovery: the triple and its four envelopes in one row, in an open serialization the organization’s own context defines. A bare row export fails that test. It moves the ontological record’s extension and abandons its warrant. The recipient inherits entities without the epistemic claims under which they were proposed, without the envelopes under which they were admitted, and without the refinement rules that authorized the transition. Strategy must then be rewritten in the next program that reads the files.

A monolithic platform whose ontology and action rules are recoverable only inside a vendor runtime also fails the test. It can preserve a cognitive history that the customer cannot replay on an open stack. It keeps the steering wheel inside the platform. Delegating the policy gate to a commercial API provider is the same failure at deployment time.

Hosting the epistemic engine is a deployment choice. The admission checks and the rules they read remain outside that engine. Replay cites the snapshot identifier and the bundle hash stored with the records and the versioned rules. The policy engine evaluates the exported bundle and does not consult a vendor procedure for the rule.

The reference implementation makes the owned-versus-rented line a packaging rule. The ledger, the policy baseline, the gate, and the gateway are owned units. The graph store, the vector index, and the model host are units that can be swapped. A swap is proven by the unit’s own check and by the projection rebuild passing with no other unit restarted. That proof is a contract check. It is not a Chapter 6 result.

## 7.2 Dual-Substrate Deployment: One Gate Core, Two Enforcement Substrates

The commitment function does not change across deployment substrates. What changes is the mechanism that makes the Ring 3/Ring 0 boundary hard to bypass. The portable element is the deterministic gate core: Ontology lookup, Praxeology transition checks, Axiology bundle evaluation, decision-record emission, and bundle-hash verification. A memory-safe `no_std` implementation is a design target for that core, not a claim that the present reference implementation is already `no_std` or formally verified. Policy updates arrive as signed bundles exported from a snapshot. A bundle update changes what the kernel admits without changing the kernel's admission semantics.

**Enterprise Compute Edition.** On host or cloud infrastructure, the boundary is enforced with virtualization and confidential-computing mechanisms where available: microVM isolation, enclave execution, measured boot, and a narrow channel such as a virtual socket between the untrusted model runtime and the gate. The model runtime receives no credentials for committed state and no network path to actuators or tools except through the gate. Firecracker, AWS Nitro Enclaves, and AMD SEV-SNP are examples of substrate mechanisms. They are not theoretical requirements, and their presence does not prove that a given deployment has configured them correctly.

**Embedded/Kinetic Edition.** On robotics, unmanned vehicles, and other mixed-criticality platforms, the same gate core is placed in a separation-kernel partition. A separation kernel is a small privileged layer that enforces spatial and temporal isolation between partitions. seL4 with mixed-criticality scheduling extensions is an example substrate. Perception and planning models run in unprivileged partitions. They communicate with the gate partition through capability-based inter-process communication, meaning messages are authorized by unforgeable capability tokens rather than by ambient access. Actuator and vehicle-bus partitions accept commands only from the gate partition. Formal verification of a separation kernel, where it applies, verifies kernel isolation properties. It does not by itself verify MOEPA's ontology, praxeology, or axiology content.

## 7.3 Comms-Denied Degradation and Commander’s Intent

In contested or disconnected operation, the absence of a human reply is not evidence that a probabilistic proposal should proceed. The gate first applies Ω and Π. If the action class requires human authorization, it requests that authorization with the epistemic statement, evidence pointers, and gate results. If no authorization arrives before the bundle-defined timeout, Λ is evaluated against Control Axiology: the signed pre-mission bundle that encodes the commander's authorized bounds for that deployment. The fallback can preserve a narrow, pre-authorized action set. It cannot create a new permission from model confidence, urgency, or missing communications. This pattern is designed to keep human judgment in the authorization chain where the mission requires it, while making the disconnected case deterministic and auditable.

## 7.4 Contrast with Weight-Embedded Alignment

Constitutional AI and similar training-time methods shape model behavior by embedding principles in training, critique, or preference optimization. Asimov's Three Laws state priority rules for imagined robots. Both are useful as proposal-shaping or design heuristics. Neither is an admission function in MOEPA's sense. A weight-embedded rule is not exported from a snapshot, does not return Ω, Π, and Λ against one fixed input, and does not produce a decision record citing the bundle hash that governed commitment. A law stated as natural-language priority also leaves entity grounding, state transition validity, and conflict handling to interpretation at runtime. MOEPA moves those questions out of the sampler: ontology grounds the entities, praxeology checks the transition, and axiology evaluates the non-compensatory subset as policy data.

## 7.5 Regulatory and Standards Alignment

The gating design is to be mapped to the NIST AI Risk Management Framework (AI RMF), to ISO/IEC 42001, and to federal AI safety directives. Mapping is not certification. This chapter does not perform the mapping, and it does not claim conformance to any of the three.

What the mapping has to preserve, when it is written, is the separation this prospectus already fixes. Graded confidence stays on the proposal. Non-compensatory constraints stay in the exported bundle. A decision records the policy snapshot identifier and the gate results. The gating design does not prove alignment.
