# The Three-Agent Trilemma: Why Hard Perimeters Fail When Work, Personal, and Self-Made Agents Collide

**Date:** December 15, 2026  
**Author:** Lucy G. Kryuchkova — Founder & CEO, Security For Humans, Inc.  
**Architecture:** PAWS™ Layer | Fiduciary Intent Loyalty™ | Intelligent Foraging Framework™

---

## The Invisible Convergence

Enterprise security models still assume a clean boundary between corporate infrastructure and personal compute. In practice, modern knowledge workers, engineers, and financial operators do not work in isolation. They run workflows across three distinct classes of agents operating simultaneously on overlapping devices, browser profiles, and OS ecosystems:

1. **Work Agents:** Provisioned by the employer, bound by corporate IT policy, designed to optimize organizational throughput and platform lock-in.
2. **Personal Agents:** Provided by consumer platforms (Meta, Apple, Google, OpenAI), designed to maximize engagement, cross-app convenience, and personal ecosystem expansion.
3. **Self-Made Agents:** Built by the operator themselves (local scripts, open-source orchestrators, MCP servers, personal automation workflows), designed purely for immediate developer speed and convenience.

Because each class answers to a different principal, optimization goal, and memory structure, **context and state routinely bleed across boundaries.** Hard network perimeters and static IAM rules are blind to this epistemic drift.

---

## The Interest Misalignment Matrix

| Agent Class | Principal & Builder | Core Optimization Goal | Memory & Context Exposure | Typical Bleed & Failure Mode |
| :--- | :--- | :--- | :--- | :--- |
| **1. Work Agents** | Employer, Enterprise IT, SaaS Vendor | Organizational throughput, cost, compliance, platform lock-in | Corporate tenant, shared workspace tools, internal RAG stores | Cross-task / cross-client context spill; treating multi-hop agent handoffs as trusted without checking provenance. |
| **2. Personal Agents** | Consumer Platform (OS, Social, Assistant) | User engagement, convenience, device integration, ecosystem expansion | Local OS state, personal contacts, browser history, personal cloud | Snooping across professional context; collapsing personal/work boundaries via unified OS/assistant access. |
| **3. Self-Made Agents** | Individual Operator / Developer | Developer speed, curiosity, immediate automation, friction reduction | Local dotfiles, unvetted MCP servers, personal keys, temporary tokens | Unvetted side-project state, tokens, or habits bleeding into enterprise environments without clear pre-execution guardrails. |

---

## Why "Surface Bleed" is an Architectural Threat

When an operator has an enterprise browser extension (Work), an OS-integrated conversational assistant (Personal), and a local terminal assistant running custom tools (Self-Made) all active on the same workstation:

### 1. Epistemic Contamination
A self-made agent pulling data from an unvetted local file or personal API can inadvertently inject poisoned context into a shared workspace clipboard or browser state. When the Work agent later summarizes or acts on that data, it executes a poisoned premise without ever knowing the source.

### 2. The Provenance Strip
When agents pass data across memory boundaries, traditional access controls only see the *last* hop. An enterprise tool-call appears to come from a valid user profile, completely unaware that the underlying prompt or action parameter originated from a personal agent's cross-app summarization.

### 3. Fiduciary Intent Failure
Static access controls only enforce "Is this user allowed to run this function?" They cannot enforce "Does this action faithfully execute the human's authentic intent, or is it responding to a compromised chain of multi-agent interactions?"

---

## The Security For Humans Approach: PAWS™ at the Execution Layer

We cannot prevent people from building or using personal and developer agents—nor should we. Efficiency gains demand multi-agent workflows. 

Instead of futile attempts to partition the physical endpoint or block local tools, **Security For Humans, Inc.** introduces the **PAWS™ (Predictive & Persistent Action Wait-state & Security) Layer**:

* **State-Transition Enforcement:** Intercepting tool and API calls *at runtime* inside isolated sandboxes (such as E2B).
* **Fiduciary Intent Verification:** Continuously calculating epistemic drift and cumulative risk before high-stakes operations execute.
* **Discrete Execution Gates:** Resolving multi-agent interactions into explicit, auditable outcomes (`Continue`, `Replan`, `PAWS`, `Stop`) rather than relying on brittle, post-hoc textual filters.

By ensuring **Fiduciary Intent Loyalty™** directly at the execution gate, enterprises can finally unlock the velocity of autonomous agents without exposing their business to silent cross-agent context drift.
