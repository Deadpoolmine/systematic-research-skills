# L1 — Chapter Structure Stream (The Architect Phase)

**Load when:** L1 phase. Design custom Section/Subsection flow chains.

**Prerequisites:** SKILL.md hard gates. L0 complete, venue known. Read [reader-first-writing.md](reader-first-writing.md).

**Interaction protocol:** See [SKILL.md](SKILL.md#universal-interaction-protocol) for clickable options format. L1 uses: section name, flow chain, figure placement, polish issue, proceed.

---

## Hard Gate

<HARD-GATE>
ONE Section at a time. Propose → confirm name → define chain → confirm chain → place figures → NEXT.
Never present all Sections at once. Every confirmation uses clickable options — never free-text.
</HARD-GATE>

---

## Process Flow

```dot
digraph l1 {
    rankdir=TB;
    "Re-read L0 + discover blueprint" [shape=box];
    "Propose Section N name (2-3 options)" [shape=box];
    "User accepts name?" [shape=diamond];
    "Define A→B→C flow chain" [shape=box];
    "User accepts chain?" [shape=diamond];
    "Place figures" [shape=box];
    "User accepts placements?" [shape=diamond];
    "Append to stream-L1.md" [shape=box];
    "More Sections?" [shape=diamond];
    "Commit L1 → proceed to L2" [shape=oval];

    "Re-read L0 + discover blueprint" -> "Propose Section N name (2-3 options)";
    "Propose Section N name (2-3 options)" -> "User accepts name?";
    "User accepts name?" -> "Propose Section N name (2-3 options)" [label="no"];
    "User accepts name?" -> "Define A→B→C flow chain" [label="yes"];
    "Define A→B→C flow chain" -> "User accepts chain?";
    "User accepts chain?" -> "Define A→B→C flow chain" [label="no"];
    "User accepts chain?" -> "Place figures" [label="yes"];
    "Place figures" -> "User accepts placements?";
    "User accepts placements?" -> "Place figures" [label="no"];
    "User accepts placements?" -> "Append to stream-L1.md" [label="yes"];
    "Append to stream-L1.md" -> "More Sections?";
    "More Sections?" -> "Propose Section N name (2-3 options)" [label="yes"];
    "More Sections?" -> "Commit L1 → proceed to L2" [label="no"];
}
```

---

## Core Loop

For EACH Section, 4 steps. Loop within each step until user accepts.

### Step 1: Propose Name
2-3 name options with purpose. Mark recommendation. User clicks one.

> **Section 1: Introduction**
> Purpose: Establish task, identify gap, present insight, preview results.
> - Introduction (standard) ← recommended
> - Introduction & Background (merged)
> - Introduction with Motivation

### Step 2: Define Flow Chain
A→B→C chain. Each item = one logical dependency. Use descriptive names ("Why existing solutions fail"), not numbers ("Step 3").

For each arrow, record the reader bridge: `A establishes <known fact> → reader asks <question> → B answers it`. Apply the because-therefore test from `reader-first-writing.md`. Reject a chain that follows implementation order but cannot explain why a reader needs the next step.

### Step 3: Place Figures

For EACH figure in this Section, specify:

1. **Purpose** — what story does this figure tell?
2. **Column** — single (`figure`) or double spanning (`figure*`)?
3. **Placement** — which chain step (A/B/C) does it belong to?
4. **Placeholder** — use `example-image-a` (from `mwe` package) during drafting. Never `\includegraphics{figs/nonexistent.png}`.

Present figures ONE AT A TIME with clickable options: Accept / Change to double-column / Move / Replace.

### Step 4: Confirm & Proceed
Append confirmed Section to L1 document. Offer: Next Section / Revise this Section.

---

## L1 Mode Differences

| Mode | L1 Action |
|------|----------|
| **Write** | Core Loop from scratch for each Section |
| **Polish (no L1)** | Extract implicit structure from draft → Critical Think → Core Loop → write `stream-L1.md` |
| **Polish (L1 exists)** | Critical review existing L1 → Critical Think → update |
| **Polish-lite** | Skip L1 entirely |

---

## Critical Think (Polish Only)

Silently review before presenting to user:

- **Structural flow** — Sections build logically? Gaps or redundancies?
- **Reader journey** — Does the draft move from familiar context to failure, need, prior response, residual gap, evidence, key idea, mechanism, and outcome? Are concepts introduced only when needed?
- **Chain fidelity** — Draft follows its extracted chain, or wanders?
- **Page budget** — Section depth matches blueprint allocation?
- **Figure placement** — At natural breakpoints? Missing visual anchors?

Present issues ONE AT A TIME: "Issue: [X]. Suggestion: [Y]. Agree?"

---

## Challenge-Design Pattern

When a Section pairs Challenges with Designs:

- **Derive challenges from root cause.** Each challenge must pass the L0 causal test.
- **Core designs** address specific challenges — make the link explicit.
- **Bonus designs** are additional contributions, not challenge-driven. Signal them as such.
- **No forced 1:1 mapping.** The number of designs is determined by contribution, not by matching challenges. Don't invent a challenge to justify a design.
- **The Introduction clearly separates** core techniques from bonus techniques in the prose.

### Refined Introduction Structure

```
Para 1: Context (familiar task/capability; minimum definitions)
Para 2: Failure + need (what goes wrong and why a new capability is required)
Para 3: Prior responses + achievements
Para 4: Residual gap + evidence (why the problem still matters)
Para 5: Key idea (semantic novelty before component names)
Para 6: Challenges as question → failure mode → required property
Para 7: Core techniques mapped to challenges; bonus techniques signposted
Para 8: Implementation + headline results
Para 9: Contributions (itemize, one line each)
```

**Key structural rules:**
- Treat this as a reader-dependency order, not a fixed paragraph count. Merge adjacent steps when the bridge remains explicit.
- State novelty → mechanism → benefit → measured outcome in that order. Do not use a performance outcome as the novelty claim.
- Prior work must establish both what is already solved and the precise boundary that creates the residual gap.
- Challenges state the mechanism and its consequence — one causal chain each. One sentence if self-evident.
- Core techniques make the challenge connection clear. Vary sentence structure — don't repeat the same frame.
- Bonus techniques are signposted as additional ("Moreover, we propose...", "We also introduce...").

---

## Figure Placement

### Placement by Role

- **Architecture/Pipeline overview** — Before component descriptions
- **Motivation graph** — Within challenge/gap step
- **Main result** — Macro-benchmarks
- **Ablation/breakdown** — Micro-benchmarks
- **Qualitative example** — After quantitative results

### Column Selection

| Figure Role | Column | Rationale |
|-------------|--------|-----------|
| Architecture/Pipeline overview | double (`figure*`) | Needs full page width for components + arrows |
| Motivation graph (single plot) | single (`figure`) | One key trend, column width sufficient |
| Main results table (wide, 5+ columns) | double (`table*`) | Many columns need full page width |
| Main results table (compact, ≤4 columns) | single (`table`) | Fits within column |
| Ablation bar/line chart | single (`figure`) | Comparison within column |
| Qualitative example | single (`figure`) | Visual detail fits column width |
| Side-by-side subfigures | single (`figure`) | Use `\subfloat` within column |

**Rules:**
- Default: single-column (`figure`/`table`). Use double (`figure*`/`table*`) only when content genuinely needs the full page.
- All figures use `width=\linewidth` — no fraction tuning. The column choice determines the width.
- During drafting, use `example-image-a` (from `mwe` package) as placeholder.

---

## Output

`docs/systematic-research/plans/stream-L1.md` — built incrementally:

```markdown
# L1 Structure: <Topic> | <venue> | YYYY-MM-DD

## Section 1: <Name>
A. <step> | Reader starts with: <known context> | Leaves asking: <question>
B. <step> | Answers: <question> | Leaves asking: <next question>
*Figures:*
- Fig 1: <purpose> | col=double | at step A | placeholder=example-image-a
- Fig 2: <purpose> | col=single | at step C | placeholder=example-image-b

## Section 2: <Name>
### Subsection 2.1: <Name>
A. <step>
```

Commit: `L1: structure for <topic>`. Proceed to L2.
