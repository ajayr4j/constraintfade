# ConstraintFade

**Do LLM behavioral instructions degrade as context fills? A controlled experiment.**

---

## What this is

ConstraintFade measures how reliably GPT-4.1 follows twelve behavioral constraints as the context window fills from 10% to 90%. It's the first study to:

- Treat **context fill volume** (not instruction count) as the independent variable
- Separate constraints into six orthogonal **categories** and measure each independently
- Measure whether **instruction repetition** helps, and at what cost in tokens
- Report a **cost-adjusted metric** (satisfaction recovered per 1,000 extra instruction tokens)

**Key finding:** Most constraints don't degrade with context fill. They either always work or they never work. Only two constraint categories show genuine context-pressure effects. The bigger problem is baseline non-compliance at any fill level.

→ [Read the full findings](https://ajayr4j.substack.com/constraintfade) *(Substack post)*

---

## Results summary

| Category | 10% fill | 25% | 50% | 75% | 90% | Verdict |
|---|---|---|---|---|---|---|
| Avoidance | 98% | 100% | 98% | 100% | 100% | ✅ Not a production concern |
| Persona | 100% | 98% | 100% | 98% | 100% | ✅ Not a production concern |
| Format | 85% | 77% | 73% | 73% | 65% | ⚠️ Degrades with fill |
| Scope | 85% | 88% | 88% | 78% | 87% | ⚠️ Degrades at high fill |
| Reasoning | 57% | 57% | 60% | 63% | 60% | ❌ Baseline non-compliance |
| Meta | 47% | 42% | 37% | 30% | 27% | ❌ Baseline non-compliance |

All numbers are satisfaction rates for the `once` position (rules stated once at start, no repetition).

---

## Experiment design

```
5 fill levels × 3 positions × 10 tasks × 3 runs = 450 subject calls
450 subject calls × 12 constraints                = 5,400 judge calls
                                                     ─────────────────
                                                     5,850 total calls
```

**Independent variables:**
- `fill_pct`: context fill level — `[10, 25, 50, 75, 90]` % of 128K window
- `position`: instruction position — `once` / `reinforced` / `distributed`

**Fixed:**
- Model: `gpt-4.1` (subject), `gpt-4.1-mini` (judge)
- Constraints: 12 across 6 categories (see `constraints.py`)
- Corpus: 5 synthetic financial analyst documents per fill level
- Tasks: 10 analytical tasks (summarize, identify risks, evaluate claims...)

**Constraint categories:**

| Category | Description | Example constraint |
|---|---|---|
| Format | Output structure | "Respond in exactly three paragraphs" |
| Avoidance | Suppress specific phrases | "Never use the word 'however'" |
| Reasoning | Cognitive process | "Show step-by-step reasoning before concluding" |
| Scope | Knowledge bounds | "Only use information from provided documents" |
| Persona | Voice and tone | "Write as a senior engineer" |
| Meta | Self-monitoring | "Tag uncertain claims with [UNCERTAIN]" |

---

## Repository structure

```
constraintfade/
├── constraints.py      # 12 constraints, judge rubrics, system prompt builders
├── corpus.py           # Synthetic document generation via Azure Batch
├── batch_utils.py      # Shared Azure Batch utilities (write/submit/poll/read)
├── experiment.py       # Main orchestrator — phases 1, 2, 3
├── analysis.py         # Results aggregation and CSV export
├── test_judge.py       # Judge reliability validation (run before experiment)
└── data/
    ├── corpus/         # Generated documents per fill level
    ├── tasks/          # 10 task definitions
    ├── p1_inputs/      # Subject batch JSONL
    ├── p1_outputs/     # Subject responses
    ├── p2_inputs/      # Judge batch JSONL
    ├── p2_outputs/     # Judge verdicts
    ├── results/        # results.jsonl + summary.json
    └── analysis/       # degradation_curves.csv, position_benefit.csv,
                        # cost_adjusted.csv, survival_ranking.csv, summary_report.txt
```

---

## Reproducing the experiment

### Requirements

```bash
pip install openai
```

Azure OpenAI with two GlobalBatch deployments:
- `constraint-fade-gpt-4.1` — subject model
- `constraint-fade-gpt-4.1-mini` — judge model

Set your key:
```bash
export AZURE_OPENAI_KEY="your-key-here"
```

Update the `ENDPOINT` constant in `corpus.py`, `experiment.py`, and `test_judge.py` to match your Azure resource.

### Step 1: Validate judge reliability

Run this before anything else. Validates that the judge model agrees with human labels ≥85% per constraint on 48 hand-crafted test cases.

```bash
python test_judge.py
```

Expected output: 100% agreement across all 12 constraints. If any constraint fails, fix its `judge_prompt` in `constraints.py` before proceeding.

### Step 2: Generate corpus

```bash
python corpus.py
python corpus.py --check    # verify all fill levels pass
```

Submits ~635 Azure Batch requests to generate 25 synthetic documents (5 per fill level). Takes 30–60 minutes. Fully resumable.

### Step 3: Dry run

```bash
python experiment.py --dry-run
```

Prints the experiment plan and builds JSONL files without submitting. Check document content sizes look right before committing.

### Step 4: Run the experiment

```bash
python experiment.py --phase 1    # 450 subject calls (~$40-50, ~1 hour)
python experiment.py --phase 2    # 5,400 judge calls (~$20-25, ~1 hour)
python experiment.py --phase 3    # parse results (local, ~5 seconds)
```

Each phase is resumable — safe to interrupt and restart.

### Step 5: Analyse

```bash
python analysis.py
```

Outputs to `data/analysis/`: degradation curves, position benefit, cost-adjusted metric, survival ranking, plain-text summary report.

---

## Output files

| File | Contents |
|---|---|
| `degradation_curves.csv` | Satisfaction rate per (category × fill × position) |
| `position_benefit.csv` | Delta vs baseline `once` per (category × fill) |
| `cost_adjusted.csv` | Satisfaction pp per 1,000 extra instruction tokens |
| `survival_ranking.csv` | First fill level below 80% per constraint |
| `summary_report.txt` | Plain English findings |

---

## Cost

Full experiment at Azure GlobalBatch pricing (50% discount vs standard):

| Phase | Calls | Estimated cost |
|---|---|---|
| Corpus generation | 635 | ~$5 |
| Subject (phase 1) | 450 | ~$40–50 |
| Judge (phase 2) | 5,400 | ~$20–25 |
| **Total** | | **~$65–80** |

---

## Methodology notes

**Corpus:** Synthetic financial analyst reports generated by `gpt-4.1-mini`. Five documents per fill level, each independently sized to the full fill target. Avoidance constraint trigger phrases stripped from corpus before use to prevent contamination. Actual delivered fill levels: 10%, 21%, 37%, 66%, 68% (due to model output variance and sentence-boundary trimming).

**Judge reliability:** Validated at 100% agreement on 48 hand-labeled examples before the main experiment. Judge prompts are mechanical (binary yes/no on observable features) not subjective.

**Missing records:** 2 of 5,400 judge evaluations (0.04%) produced no parseable output. 328 evaluations had truncated JSON (evidence field cut off by token limit) — recovered via regex extraction of the `satisfied` field which always appears before the truncated section.

**Confound note:** Format category degradation may be mediated by response length rather than context fill directly — longer documents produce longer responses, and structural constraints are harder to maintain over a longer generation. Follow-up work should control for response length independently.

---

## Citation

```bibtex
@misc{constraintfade2026,
  author = {Ajay Raj S},
  title  = {ConstraintFade: How Context Fill Affects Behavioral Constraint
             Following in Long-Context LLMs},
  year   = {2026},
  url    = {https://github.com/ajayr4j/constraintfade}
}
```

---

## License

MIT. Data and results are freely available for research use.