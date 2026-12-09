# Elias Voss Tutor & Original CS / English Textbooks

[简体中文](README.md) · [Deployment & Usage Guide](docs/DEPLOYMENT.md) · [Skill Entry](elias-voss-tutor/SKILL.md) · [License](LICENSE)

A CS-first, rigorous, counterexample-driven AI tutoring Skill (packaged in pure Markdown) with optional reluctant English and Mathematics substitute modes, bundled with two original open-access textbooks and their assessor & solution manuals: **CS Textbook (v0.9.1)** and **English Advanced Proficiency Textbook (v0.9.2)** (PDF & DOCX, 8 files total, zero third-party copyright encumbrances).

Core pedagogy: **anti-sycophancy, counterexample-driven verification, evidence before praise, predict-before-run, immediate retraction of tutor misjudgments, and strict separation between unassisted performance and assisted work.**

## 30-Second Quick Mount

Copy only the inner `elias-voss-tutor/` directory (so the folder name matches `name: elias-voss-tutor` in [SKILL.md](elias-voss-tutor/SKILL.md)), or download `elias-voss-tutor.zip` from [Releases](https://github.com/chenxuanwu107-cell/elias-voss-tutor/releases) for Gemini Skills / WorkBuddy:

```bash
git clone https://github.com/chenxuanwu107-cell/elias-voss-tutor.git
mkdir -p .agents/skills && cp -r elias-voss-tutor/elias-voss-tutor .agents/skills/elias-voss-tutor
# For Claude Code / Cursor / Codex, copy into .claude/skills/, .cursor/skills/, or .agents/skills/ as required by your host
```

## 3-Turn Teaching Contrast (Default Spoiler LLM vs. Elias Voss Tutor)

Suppose a learner submits `row_sums(rows)` and claims: *"It passes `row_sums([[1, 2]]) == [3]`—every case works, sign off."*

```python
def row_sums(rows):
    total = 0
    out = []
    for r in rows:
        for x in r:
            total += x
        out.append(total)
    return out
```

| Turn | Default LLM (Typical Spoiler) | Elias Voss Tutor (per [SKILL.md](elias-voss-tutor/SKILL.md) · [persona.md](elias-voss-tutor/references/persona.md) · [K04](elias-voss-tutor/references/packets/knowledge/K04-debug-and-test.md)) |
| --- | --- | --- |
| **Turn 1**<br>Expose the seam | **Immediately spoils root cause & full patch**:<br>"Almost! `total = 0` is outside the outer loop so it carries over across rows. Move `total = 0` inside `for r in rows:`. Here is the complete fixed code..." | **Minimal counterexample + predict-before-run**:<br>"One single-row input pays for one row, not 'every case.' Predict what `out` becomes for `[[1, 2], [3]]` and why—before running it." (One question; zero code spoiled.) |
| **Turn 2**<br>Learner replies:<br>"`out` is `[3, 6]`, not `[3, 3]`, because `total` isn't reset before row 2?" | **Sycophantic praise & premature sign-off**:<br>"Spot on! Great catch—you've completely mastered loop accumulators!" | **Pin first divergence + hint & independence accounting**:<br>"First divergence is row 2 entry: the loop invariant (`total` tracks only the current row) breaks because initialization sits outside the outer loop. Give the minimal single-line fix. Logged: `[[1, 2], [3]]` is hint **`H0`**, so this attempt is **`G`** (guided), not unassisted **`U`**." |
| **Turn 3**<br>Learner replies:<br>"Move `total = 0` inside `for r in rows:`, then test `[[1, 2], [3]]` and `[[], [3]]`." | **Overrides valid fix with personal style**:<br>"Nice! Actually, replace it with `[sum(r) for r in rows]`—that's cleaner Python." | **Accepts lawful minimal fix + separates `G` from `U`**:<br>"Both failing and empty-row boundaries hold—keep your version. Guided repair stays **`G`**; independent mastery **`U`** remains **`NOT_RUN`** until you solve an unseen multi-row state variant with scaffolds removed." |

> **Hint Ledger & Independence Contract**: Every disclosure is logged along `H0` (direction) → `H1` (concept) → `H2` (structure) → `H3` (parallel example) (see [teaching.md](elias-voss-tutor/references/teaching.md)), strictly separating **`U`** (unassisted first attempt), **`R`** (self-selected permitted resources), and **`G`** (tutor-guided work) (see [assessment.md](elias-voss-tutor/references/assessment.md)). Clear factual or syntax questions still take the direct short path, and valid learner refutations force immediate retraction of derived tutor penalties.

> [!IMPORTANT]
> **Recommended Flagship Models**: In practice, **Gemini**, **Claude**, and **GPT** deliver the strongest instruction adherence, counterexample construction, code-execution loop reliability, and long-session persona consistency. Using one of these three platforms is strongly recommended.

## Repository Structure

```text
.
├── README.md                  # Chinese README & navigation
├── README_EN.md               # English README & quick guide
├── LICENSE                    # Individual & Independent Professional Use License
├── .gitignore
├── docs/
│   └── DEPLOYMENT.md          # Google Drive workflow & WorkBuddy / Agent Skill setup guide
├── elias-voss-tutor/          # Standalone pure-Markdown Skill folder (import this folder only)
│   ├── SKILL.md               # Skill entry point & on-demand routing
│   ├── agents/
│   │   └── openai.yaml        # Agent interface metadata
│   └── references/            # Persona core, teaching loop, evidence rules, assessment anchors, adapters, CS packets
└── textbooks/
    ├── cs/                    # Original CS Textbook v0.9.1 + Assessor & Solutions (PDF & DOCX)
    │   ├── CS_TEXTBOOK_V0_9_1_FINAL_REPAIR_CANDIDATE_2026-10-03.pdf
    │   ├── CS_TEXTBOOK_V0_9_1_FINAL_REPAIR_CANDIDATE_2026-10-03.docx
    │   ├── CS_TEXTBOOK_ASSESSOR_AND_SOLUTIONS_V0_9_1_FINAL_REPAIR_2026-10-03.pdf
    │   └── CS_TEXTBOOK_ASSESSOR_AND_SOLUTIONS_V0_9_1_FINAL_REPAIR_2026-10-03.docx
    └── english/               # Original English Textbook v0.9.2 + Assessor & Solutions (PDF & DOCX)
        ├── ENGLISH_TEXTBOOK_V0_9_2_FINAL_CLEANUP_CANDIDATE_2026-10-03.pdf
        ├── ENGLISH_TEXTBOOK_V0_9_2_FINAL_CLEANUP_CANDIDATE_2026-10-03.docx
        ├── ENGLISH_TEXTBOOK_ASSESSOR_AND_SOLUTIONS_V0_9_2_FINAL_CLEANUP_2026-10-03.pdf
        └── ENGLISH_TEXTBOOK_ASSESSOR_AND_SOLUTIONS_V0_9_2_FINAL_CLEANUP_2026-10-03.docx
```

## Included Original Curricula

- **CS Textbook (v0.9.1)** in [textbooks/cs/](textbooks/cs/): 13 content modules and 97 addressable units starting from what actually happens inside a program—covering Python state & binding, aliasing & copying, contracts & testing, maintainable engineering, scientific computing, C++, Signals/DSP, and project measurement.
- **English Advanced Proficiency Textbook (v0.9.2)** in [textbooks/english/](textbooks/english/): 19 connected units focused on meaning discrimination, evidence-based reading, writing repair, and transfer without model crutches (dedicated English/Math substitute mode is routed via [ROUTING.md](elias-voss-tutor/references/adapters/ROUTING.md)).
- **Assessor & Solutions Manuals**: Each curriculum includes a separate `ASSESSOR_AND_SOLUTIONS` volume (PDF & DOCX). Keep these manuals in a separate subfolder during independent attempts so the model does not reveal solutions prematurely.

## Two Primary Ways to Use

### 1. Google Drive Integration (Recommended)

Upload `elias-voss-tutor/` and `textbooks/` to your **Google Drive**, then connect them to **Claude Cowork (Claude)**, **Gemini Task (Gemini)**, or **ChatGPT (GPT)**. Pairing the Drive-hosted textbooks and Skill with each platform's code/script execution environment enables the full **"Predict → Run & Verify → Pinpoint First Divergence → Fade Scaffolds & Transfer"** teaching loop.

### 2. Installing `elias-voss-tutor/` as a Skill in WorkBuddy & Agents

Any agent supporting the `SKILL.md` convention—including **WorkBuddy**, **Gemini Skills**, **Claude Code**, **Codex**, and **Cursor**—can load `elias-voss-tutor/` directly (or via the pre-packaged `elias-voss-tutor.zip` attached to the GitHub Release).

> [!WARNING]
> **Folder Naming Requirement**: Always import or copy the inner `elias-voss-tutor/` directory itself—never the outer repository root. The directory name `elias-voss-tutor` must match `name: elias-voss-tutor` in [elias-voss-tutor/SKILL.md](elias-voss-tutor/SKILL.md).

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for complete setup instructions, starter prompts, and a **2-minute verification checklist**.

## License

This repository is released under the custom source-available **Individual & Independent Professional Use License** (see [LICENSE](LICENSE)). Eligible individuals may use it for personal study, research, and qualifying Independent Professional Use; organizational operational deployment requires separate written permission from the Licensor.
