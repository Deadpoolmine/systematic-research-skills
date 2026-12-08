# L3 — Consistency Check Stream (The Auditor Phase)

**Load when:** executing L3 (write or polish). Systematic cross-validation protocol.

**REQUIRED BACKGROUND:** SKILL.md hard gates. L2 complete.

## Checklist

All 7 checks must pass. Checks 1-6 validate **structure**; Check 7 validates **prose quality**.

### Structural Checks (1-6)

| # | Check | Method | Pass Condition |
|---|-------|--------|---------------|
| 1 | **Thesis Trace** | Every Section claim maps to ≥1 L0 core point | No orphan claims |
| 2 | **Design Coverage** | All L0 design points (#5) appear in L2 | 100% coverage |
| 3 | **Challenge-Response + Causal** | Introduction challenges match L0 #3 AND each passes the causal test ("would solving the root cause eliminate this?") | Exact match + causal link verified. No orphan challenges |
| 4 | **Result Consistency** | L2 results match L0 #6 summary | No contradiction; draft mode: setup consistent + [TODO] markers present |
| 5 | **Section Contract** | Each Section fulfills its L1 A→B→C chain | All chain items addressed |
| 6 | **Contribution Alignment** | Contributions = L0 design points + key results | No extras, no omissions |

### Prose Quality Check (7) — Reader-First Line-by-Line Polish

**Read [reader-first-writing.md](reader-first-writing.md), then read the ENTIRE paper linearly, sentence by sentence. Do NOT skip or skim.**

<HARD-GATE-L3-PROSE>
Check 7 MUST be performed by reading the full paper from abstract to conclusion, in order.
Do NOT check by Section in isolation — read across Section boundaries.
After sub-checks 7a-7i pass, perform a SECOND dedicated pass for length only: split every paragraph > 6 sentences and every sentence > 30 words.
</HARD-GATE-L3-PROSE>

| Sub-Check | What to Verify | Fix Action |
|-----------|---------------|------------|
| **7a. Sentence length** | Hard cap: 30 words. Flag every sentence > 25 words. No run-ons. | Split at nearest clause boundary |
| **7b. Paragraph length** | Hard cap: 6 sentences. Flag every paragraph > 5 sentences. One idea = one chain step. | Split at logical break; if impossible, the L1 chain step is too broad |
| **7c. Conciseness** | Every sentence earns its place. Remove: filler ("it is worth noting", "interestingly", "in particular"), redundant clauses, hedging ("may potentially", "could possibly"), meaningless enumerations (if sentence works without the list, delete it), AI-smell phrases ("a new class of", "concrete challenges", "design points" → "designs"). | Cut in-place |
| **7d. Paragraph structure** | Every paragraph = topic → support → conclude/transition (总分总). First sentence declares point. | Restructure if topic sentence buried |
| **7e. Inter-paragraph flow** | Each paragraph's last sentence bridges to next paragraph's topic. No jumps. | Add transition or reorder |
| **7f. Vocabulary** | No obscure words. No AI-smell words. Replace: ameliorate→improve, delineate→describe, elucidate→explain, heretofore→previously, utilize→use, facilitate→help, leverage→use, mitigate→reduce, paradigm→approach, efficacy→effectiveness, instantiates→realizes/achieves, plateau(verb)→stall/top out, "a new class of"→delete, "closed loop"→describe what the cycle achieves, "design points"→"designs". | Replace in-place |
| **7g. Pronoun clarity** | Every "this", "it", "they" has an unambiguous antecedent in same or previous sentence. | Replace with explicit noun |
| **7h. Symbol hygiene** | No `---` as causal connector (replace with period + new sentence). No `$\rightarrow$` in prose (use "from A to B, then C"). No internal notation leaking into text (e.g., "(DP1 → C1)" labels). | Rewrite in-place |
| **7i. List formatting** | Inline enumerations use `First, ... Second, ... Third, ...` with `\textit{italic lowercase}` names. Standalone lists use `\begin{itemize}`, never `\begin{enumerate}`. Contribution bullets are single line — no subordinate clauses. | Reformat in-place |
| **7j. Causal clarity** | Core techniques clearly linked to their challenges; bonus techniques not forced into challenge-response framing. Problem and key-idea bullets are separate items. | Rewrite in-place |
| **7k. Reader question continuity** | Each paragraph starts from established context and answers the question raised by the previous paragraph. No concept, definition, or component appears before the reader knows why it matters. | Reorder at the earliest broken transition; update L1 if needed |
| **7l. Claim ladder** | Novelty, mechanism, benefit, and measured outcome remain distinct and appear in that order. Prior work's achievement precedes its residual limitation. | Rewrite framing; demote outcomes presented as novelty |
| **7m. Cross-section echo** | Abstract, Introduction, Background, Motivation, Design, and Evaluation tell the same story at increasing resolution. Challenges, components, and evaluation questions preserve order and meaning. | Fix the earliest HLS level where framing diverges |

**Execution:** First perform a reader simulation pass for 7k-7m without editing sentences: after each paragraph, record what the reader knows and asks next. Fix structural breaks at L1 before polishing wording. Then read linearly and fix each sentence-level issue. After the full pass, do a dedicated pass checking ONLY 7a + 7b, then a pass for 7h + 7i. Re-read once more to verify fixes did not break the reader journey.

## Draft Mode (Check #4)

If L0 #6 status = "In progress": verify setup matches L0, [TODO] markers present, no unmarked fabricated numbers. Relaxed — pass with note.

## Resolution Protocol

For each issue: identify **root cause** (L0 omission? L1 gap? L2 drift?). Fix at earliest level. Re-run all 7 checks after fixes.

## User Review

Present the consistency report to the user. For each issue found:

> **Issue:** Check 2 failed — DP2 not covered in L2.
> **Root cause:** L1 Design chain omitted DP2.
> **Fix:** Update L1 → re-dispatch L2 agent for that Section.
> Options: Apply fix / Skip (explain why) / Discuss

After all issues resolved and report shows zero issues → user approves → commit.

## Report Format

```markdown
## L3 Consistency Report — <Topic>

### ✅ Structural (Checks 1-6)
- Check 1: all claims trace to L0
- Check 3: all challenges pass causal test
- Check 4: draft mode — setup consistent, [TODO] marked

### ⚠️ Structural Issues
- Check 2: DP2 not covered → root: L1 Design chain omitted DP2 → fix L1, re-draft L2
- Check 3: P2 fails causal test → reclassify as observation or remove

### ✅ Prose Quality (Check 7)
- 7a: 5 sentences > 30 words split
- 7b: 3 paragraphs > 6 sentences split
- 7c: 12 filler phrases removed
- 7d: 2 paragraphs restructured (topic sentence buried)
- 7e: 4 transitions added between paragraphs
- 7f: 10 obscure/AI-smell words replaced
- 7g: 6 ambiguous pronouns clarified
- 7h: 3 em-dash causal links rewritten, 2 arrow chains removed
- 7i: 2 contribution bullets trimmed to single line
- 7j: 1 bonus technique mislabeled as core, 1 merged problem+idea bullet split
- 7k: 3 concepts moved after their motivation; 2 paragraph bridges restored
- 7l: 1 performance outcome demoted from novelty to measured benefit
- 7m: challenge/design/evaluation order aligned across 4 Sections
```

## Transition

All checks pass → commit `paper/` with `L3: final for <topic>`.
