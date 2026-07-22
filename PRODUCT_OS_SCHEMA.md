# Product OS — Schema v0.2

A Product OS document is a markdown file containing fenced YAML blocks. The YAML must parse. Markdown prose between blocks is allowed for reasoning and notes; the YAML blocks are the canonical model. Machine consumers read only the YAML.

## Required structure, in order

### 1. Header

```yaml
product_os:
  product: <name>
  schema_version: "0.2"              # schema version, fixed
  model_version: "0.1"               # increments as this product's model evolves
  skill_version: "0.2"               # version of the skill that produced this file
  provenance: given|inferred|hybrid  # dominant provenance of the whole model
  date: YYYY-MM-DD
  modelled_by: <person or agent>
  session_type: cold|informed        # cold = one-line idea only; informed = domain expert answered questions
```

### 2. Objective

```yaml
objective:
  primary: <one behavioural or systemic outcome, verb-led>
  secondary:
    - <ranked list, may be empty>
  provenance: given|inferred|hybrid
```

### 3. Compounding

Captures the founder's flywheel thesis. Stated at Step 2, before the interaction model exists. Verified at Step 8 in `alignment.compounding_check`. Required section. If nothing is claimed to compound, say so explicitly with a one-line reason.

```yaml
compounding:
  # Hypothesis stated before the interaction model is built.
  # Verified in alignment.compounding_check once interactions are modelled.
  what_compounds:
    - <asset, trust, capability, coverage, or reach the builder believes grows every time the primary loop runs>
  how_it_compounds:
    - <mechanism by which repeated runs make the next run easier, cheaper, or more valuable>
  requires_nurturing:
    - <ingredient that must be maintained deliberately for compounding to continue>
  provenance: given|inferred|hybrid
```

### 4. Domain

```yaml
domain:
  type: physical|digital|hybrid
  environments:
    - <concrete environment>
  provenance: given
```

### 5. Entities

Actors and objects. Include the optional `states` and `state_change_interaction` fields when the same entity has meaningful distinct states (e.g., user vs non-user of the same product class).

```yaml
entities:
  - name: <Entity>                              # PascalCase, singular
    kind: actor|object
    qualifies_by: <what makes it able to participate>
    states: [<state_a>, <state_b>]              # optional
    state_change_interaction: <interaction>     # required when states present; must match an interaction name
    provenance: given|inferred
```

### 6. Relationships

Directed triples. Every entity listed above must appear in at least one.

```yaml
relationships:
  - from: <Entity>
    verb: <verb>
    to: <Entity>
    provenance: given|inferred
```

### 7. Interactions

```yaml
interactions:
  - name: <snake_case_name>
    actors: [<Entity>, ...]
    effect: <what it creates, changes, consumes, or expires>
    provenance: given|inferred
```

### 8. Constraints

```yaml
constraints:
  - rule: <snake_case_rule>
    statement: <plain-language rule>
    protects: <what integrity it preserves>
    provenance: given|inferred
```

### 9. Alignment findings

Qualitative only. No numeric scores. Includes the non-permanence check and missing-capability categories.

```yaml
alignment:
  supports_objective:
    - interaction: <name>
      how: <one line>
  unclear_contribution:
    - interaction: <name>
      concern: <one line>
  unsupported_outcome_components:
    - <outcome aspect with no interaction pathway, or empty>
  isolated_entities:
    - <entity with no relationships, or empty>
  compounding_check:
    status: confirmed | revised | absent
    what_actually_compounds:              # required if status is revised; empty list if absent
      - <what the interaction model actually supports>
    reason: <what in the interaction model produced this verdict>
    provenance: verified
  non_permanence_check:
    orientation: designed_for_permanence|designed_to_catalyse|hybrid
    what_would_replace_this_product: <what would exist if the product's work succeeded completely>
    provenance: given|inferred|hybrid
  missing_capabilities:
    - capability: <what comparable product classes typically require>
      category: measurement_independence|external_anchoring|handover_mechanism|trust_accrual|membership_substance|other
      reason: <why this class of product needs it>
```

### 10. Predicted emergence (hypotheses)

Testable hypotheses, not forecasts. Each must be phrased so it could later be checked against reality.

```yaml
emergence_hypotheses:
  - hypothesis: <behaviour that may arise if interactions repeat>
    depends_on: [<interactions or constraints>]
    testable_signal: <what observable evidence would confirm or refute it>
```

### 11. Open questions

```yaml
open_questions:
  - <question the builder must resolve before implementation>
```

## Rules

- snake_case for interaction and constraint names.
- Entity names in PascalCase, singular.
- No implementation vocabulary anywhere in the YAML (no screens, feeds, notifications, databases, tech stack).
- A Product OS document with unresolved dangling references (a relationship or interaction naming an undeclared entity, or a state_change_interaction pointing at a non-existent interaction) is invalid.
- Every `inferred` item needs a reason recorded either inline or in surrounding prose.
- The `compounding` section is required. If nothing is claimed to compound, state that with a one-line reason.
- The `alignment.compounding_check` block is required and must verify the `compounding` hypothesis against the interaction model. Verdict is `confirmed`, `revised`, or `absent`.
- The `non_permanence_check` is required. Neither orientation is preferred; the model must be explicit about which it holds.
