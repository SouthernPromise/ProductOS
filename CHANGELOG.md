# Product OS Skill — Changelog

## v0.2 — 2026-07-20

Renamed from "product-emergence" to "product-os". Artifact renamed from PMS (Product Model Specification) to Product OS document. Sits alongside Founder OS in the same naming family.

Additions (surfaced from the HeadsUp modelling session, generalised to be product-agnostic):

- **Compounding hypothesis + verification (two-touch)**. Step 2 records the founder's compounding thesis before the interaction model exists, provenance `given`. Step 8 verifies the hypothesis against the built model inside `alignment.compounding_check`, provenance `verified`, with three possible verdicts: confirmed, revised, or absent. This structure was chosen deliberately over adding a separate verification step: the alignment check is already the model's natural verification point, and adding steps for every check would inflate scope. The two-touch pattern also creates useful calibration data over time on how often founder intuition about compounding matches the built model.
- **State check for two-state entities** (Step 4 extension). A "user" and "non-user" of the same product class is one entity in two states, not two entities. Example: people who use TikTok directly and people who consume TikTok content via WhatsApp status are the same population in two states. Modelling them as one entity with a named state-change interaction preserves the interaction that changes state.
- **Non-permanence check** (Step 8 extension, required in schema). Explicit orientation: does the product succeed when its own tools become less necessary? Catalyst orientation (Uber proving urban transport demand, Duolingo producing fluent speakers) versus lock-in orientation (most SaaS). Neither is preferred; the model must be explicit.
- **Capability library** (Step 8 extension). Systematic checks against measurement independence, external anchoring, handover mechanism, trust accrual, and membership substance. Not every category applies to every product; the library gives the alignment check something to test against by default rather than by chance.

Schema changes:

- Header key `pms:` renamed to `product_os:`. Field `pms_version` renamed to `schema_version`.
- New required section: `compounding:` between objective and domain, framed as a hypothesis stated before the interaction model exists.
- Entities may declare optional `states` and `state_change_interaction`.
- Alignment section adds required `compounding_check` block (verifies the compounding hypothesis against the built model), required `non_permanence_check` block, and a `category` field on `missing_capabilities`.

Migration from v0.1 PMS documents:

- Rename `pms:` header key to `product_os:` and `pms_version` to `schema_version`.
- Add a `compounding:` section as a hypothesis. If nothing is claimed to compound, state that explicitly.
- Add an `alignment.compounding_check` block verifying the hypothesis (existing v0.1 alignment findings usually contain the material needed to verify).
- Add a `non_permanence_check:` block under `alignment:`.
- Existing entities, relationships, interactions, and constraints remain valid without change.
- Add `category:` to existing `missing_capabilities` entries where a category clearly fits; leave as `other` otherwise.

## v0.1 — 2026-07-19

Initial release under the name "product-emergence" with artifact "Product Model Specification (PMS)".

- Product Exploration Mode: 8-step conversational flow from outcome to Product Model.
- PMS Schema v0.1: markdown with parseable YAML blocks; header carries skill version, model version, provenance, and session type.
- Alignment check: qualitative findings only. No numeric contribution scores (no measurement basis exists yet).
- Emergence output reframed as testable hypotheses with observable signals.
- Missing capabilities named without prescribing implementations.
- One worked example: ride-hailing platform (informed session, modelled from public domain knowledge).
- Corpus notes template with pre-registration fields for calibration testing.

Known limitations, accepted for v0.1:

- Explicit invocation only; no auto-interception of build requests.
- Missing-capability detection relies on the model's general knowledge, not a curated archetype library.
- No deterministic validation tooling; schema conformance is checked by the model following instructions.
