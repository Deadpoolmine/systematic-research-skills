# Reader-First Writing

**Load when:** designing, drafting, or auditing paper prose in L1-L3.

Human-friendly writing follows the reader's questions, not the author's implementation order. At every point, a reader should know why the next concept is needed before being asked to understand it.

## Reader Journey

Use this default progression unless the venue blueprint requires otherwise:

1. **Context** — What familiar task or capability are we discussing?
2. **Failure** — What goes wrong, and for whom?
3. **Need** — Why does that failure require recovery or a new capability?
4. **Prior response** — What has prior work already achieved?
5. **Residual gap** — What remains unsolved despite those advances?
6. **Evidence** — How often or how severely does the gap matter?
7. **Key idea** — What changes the way the problem is approached?
8. **Mechanism** — What challenges arise, and how does each core technique address one?
9. **Outcome** — What does the implementation demonstrate?

This is a dependency order, not a paragraph template. Merge or split steps as needed, but do not present an answer before the reader understands its question.

## Known-to-New Rule

For every paragraph and section transition:

- Start from a term, fact, or problem established in the previous context.
- Introduce one important new concept at a time.
- Explain why the concept is needed before naming internal components.
- Define a term at first use only when the reader needs it; do not front-load a glossary.
- End by creating the question answered next. Avoid empty summaries that do not advance the argument.

Apply the **because-therefore test** between adjacent steps: "Because the reader now knows X, they can accept Y; therefore they will ask Z." If this cannot be stated plainly, reorder or add the missing bridge.

## Claim Ladder

Keep these roles distinct:

- **Novelty:** the new semantic capability or insight.
- **Mechanism:** how the system realizes it.
- **Benefit:** what useful work or property it preserves or improves.
- **Outcome:** measured effects such as time, tokens, accuracy, or overhead.

Do not promote an outcome into the novelty claim. Do not introduce mechanisms before the gap and key idea make them necessary.

## Challenge Paragraphs

Each challenge must contain three parts:

1. **Question:** what capability is required?
2. **Failure mode:** why the straightforward approach fails in a concrete case.
3. **Required property:** what a successful design must guarantee.

Operation names are examples, not categories. Classify state or actions by semantics and dependencies, not by whether they are called `read`, `write`, or `list`.

## Cross-Section Echo

The paper should repeat one argument at increasing resolution:

- **Abstract:** problem -> gap -> key idea -> evidence.
- **Introduction:** full reader journey and headline results.
- **Background:** only definitions and prior capabilities needed by that journey.
- **Motivation:** evidence that establishes the gap and derives challenges.
- **Design:** components in the same order as the challenges they answer.
- **Evaluation:** questions in the same order as the claims they validate.

Repetition is acceptable when resolution changes. Contradictory framing or a new top-level story is not.

## Human-Friendly Language

- Prefer actors and actions: "checkpoint rollback discards later work" over abstract noun chains.
- Use one stable term per concept. Change a term only when the concept changes.
- State the point before qualifications, except when the qualification changes whether the claim is true.
- Keep evidence beside the claim it supports.
- Use concrete failure cases to explain difficulty; follow with the general rule.
- Delete implementation detail from early motivation unless it is required to understand the gap.

## Reader Simulation

After each paragraph, ask:

1. What does the reader know now?
2. What question will they naturally ask next?
3. Does the next paragraph answer that question?
4. Did any term, claim, or component appear before its motivation or definition?

Any failed answer is a structural issue, not a language-polish issue.