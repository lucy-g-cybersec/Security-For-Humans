# Three Types of Agents, One Shared Surface: Why Hard Perimeters Fail Without Fiduciary Intent Loyalty™

**Date:** December 15, 2026  
**Author:** Lucy G. Kryuchkova — Founder & CEO, Security For Humans, Inc.  
**Architecture:** PAWS™ Layer | Fiduciary Intent Loyalty™ | Intelligent Foraging Framework™

---

## Executive Thesis

Enterprise security models still assume a clean boundary between corporate infrastructure and personal compute. In practice, modern engineers and financial practitioners operate across **three distinct classes of autonomous and semi-autonomous agents**—often on overlapping devices, browser profiles, and OS ecosystems.

Because each agent class optimizes for a different principal and incentive structure, context, memory, and state routinely bleed across boundaries. Static access controls and hard perimeters cannot prevent contaminated assumptions from propagating downstream.

---

## The Three Agent Classes & Interest Misalignment

| Agent Type | Who Builds / Runs It | Primary Interest in Mind | Typical Bleed & Failure Mode |
| :--- | :--- | :--- | :--- |
| **1. Work Agents** | Employer, enterprise IT, or vendor | **Organizational & platform optimization**—throughput, cost, policy compliance, and vendor ecosystem lock-in | Cross-task or cross-client context spill; treating internal agent handoffs as trusted without checking provenance |
| **2. Personal Agents** | Consumer platforms (e.g., Meta, assistant/OS ecosystems) | **Platform engagement, graph expansion, and user convenience**—surfacing connections, keeping users in the loop, and leveraging cross-app/device context | Snooping across contacts, messages, or device surfaces; collapsing personal and professional boundaries |
| **3. Self-Made Agents** | Individual builder / engineer (often on personal devices or home setups) | **Builder speed, curiosity, and convenience**—shipping fast, experimenting, or automating personal tasks | Unvetted side-project state, tokens, or habits bleeding into work contexts—or vice versa—without clear guardrails |

---

## Why Hard Perimeters Break Down in Regulated Environments

In high-trust sectors such as wealth management and financial services, fiduciary duty requires strict adherence to client intent, data confidentiality, and auditability. Hard perimeters fail under multi-agent bleed for three structural reasons:

1. **Point-in-Time vs. Trajectory Blindness:** A perimeter validates whether an identity or token is authorized to make a call at $t_0$. It does not inspect whether the agent's underlying state or belief was poisoned or diluted across prior hops.
2. **Provenance Stripping:** As context moves through summarization layers, shared scratchpads, or long-term memory stores, origin metadata is lost. Downstream agents treat mixed personal/external context as vetted operational state.
3. **Opaque Object-Graph Coupling:** Consumer and OS-level integrations surface associations across local data stores in ways that often lack clear deterministic audit trails—even to the engineers building them.

---

## Runtime Enforcement via Fiduciary Intent Loyalty™ & PAWS™

Rather than relying solely on static perimeter isolation, **Security For Humans** enforces **Fiduciary Intent Loyalty™** directly inside the runtime cognition loop via the **PAWS™ Layer**:

- **Provenance-Aware State Tracking:** Preserves trust boundaries and origin markers across multi-hop agent transitions so external or personal-surface context cannot silently inherit internal fiduciary authority.
- **Deterministic Runtime Invariants:** Continuously evaluates intent drift, cumulative risk, and execution velocity before high-consequence actions commit—triggering deterministic gates (`Continue`, `Replan`, `PAWS`, `Stop`) when behavior diverges from the human principal's declared mandate.
- **Cross-Environment Resilience:** Protects execution integrity across enterprise deployments, consumer-adjacent surfaces, and developer sandbox environments without blocking legitimate builder velocity.

---

*Security For Humans, Inc. — Model-agnostic runtime security for agentic AI.*  
*Web: [securityforhumans.com](https://securityforhumans.com) | GitHub: [lucy-g-cybersec/Security-For-Humans](https://github.com/lucy-g-cybersec/Security-For-Humans)*
