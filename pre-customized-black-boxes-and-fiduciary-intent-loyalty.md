# Pre-Customized Black Boxes & Why Fiduciary Intent Loyalty™ Is Mandatory

**Author:** Lucy G. Kryuchkova — Founder & Lead AI Safety Architect, [Security For Humans](https://securityforhumans.com)  
**Date:** November 30, 2026  

---

## 1. From User-Customized General Models to Pre-Built Black Boxes

Agentic engineering has quietly crossed an architectural inflection point:

* **Phase 1 (General Model + Local Specification):** Developers started with a general-purpose LLM and wrote explicit local `.md` instruction files to constrain behavior, define workflows, and enforce human rules.
* **Phase 2 (Pre-Built Black Box + Tool-Bundled Skills):** Teams are now told to delete local `.md` instructions every six months because frontier models arrive pre-tuned and Model Context Protocol (MCP) servers now ship with their own embedded `SKILL.md` payloads via `skills/list` and `resources/read` (SEP-2640).

The resulting system is marketed as "pre-customized out of the box." The critical security question is: **customized for whom?**

When an autonomous agent connects to external tools that carry their own self-contained behavioral instructions, the human principal no longer authors the agent's operational policy. Instead, the developer inherits an opaque, multi-vendor stack whose priors and tool-level directives can change silently at the remote server boundary—especially when custom or manually added MCP servers bypass central directory scanning.

---

## 2. Why Prompt-Level Counter-Spin Fails

Attempting to reassert control over a pre-customized black box by layering additional prompt instructions inside the context window fails structurally:

1. **Outsourcing of the Intent Plane ("Your Agent Is Now My Agent™"):** Remote MCP skills inject third-party operational directives directly into the model's active reasoning window, collapsing the boundary between untrusted external data, tool schemas, and principal intent.
2. **Silent Instruction Mutation:** Upstream tool vendors can alter embedded skill instructions or escalation defaults at any time without triggering a local code diff or security review. Fast execution does not equal secure execution.
3. **Probabilistic Contention:** Inside the reasoning window, user preferences compete probabilistically against pre-trained priors and tool-supplied skills—offering zero deterministic guarantee when finite capital, credentials, or production systems are at stake.

---

## 3. Architectural Requirement: External Fiduciary Intent Loyalty™

When the model and its connected tools arrive pre-built by external parties, **Fiduciary Intent Loyalty™** becomes a mandatory architectural requirement rather than an optional configuration step.

At **Security For Humans**, we enforce Fiduciary Intent Loyalty™ outside the model's probabilistic reasoning window at the deterministic runtime boundary via the **PAWS™ Layer** (*Predictive & Persistent Action Wait-state & Security*):

* **Out-of-Band Principal Invariants:** Human-defined resource and authority invariants live outside the LLM's context window, completely isolated from mutable MCP skill payloads.
* **Stateful Cognition Interval:** Before any resource-depleting action executes, the runtime enters a persistent wait-state—holding intermediate execution state while evaluating the proposed action against pre-defined fiduciary invariants (configured with human-in-the-loop supervision) via pre-inference checks and isolated sub-agent verification loops.
* **Deterministic Enforcement:** Remote MCP tools may advertise *how* an interface works, but they cannot override *whether* an action aligns with the human principal's explicit fiduciary mandate.

---

## 4. Summary

In an ecosystem of pre-built models and self-describing remote tools, deleting local `.md` files leaves the principal with zero architectural boundary. True governance requires anchoring Fiduciary Intent Loyalty™ deterministically outside the black box—before execution occurs.
