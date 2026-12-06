# R&D Ingredient Directory — Free Agent Kit

> SYNTHETIC DEMO DATA — fictional. Not a real company, person, invoice, bank account, tax identifier, employee, or payment. For playbook testing only.

**What it does:** Reads supplier spec sheets and emails, maintains a draft ingredient master for food and personal-care formulation teams, flags gaps, conflicts and expiring certificates, drafts supplier queries, and answers formulator questions with citations. A regulatory or R&D lead signs off; the agent never approves an ingredient for use.

**Module:** R&D · Formulation / Ingredient master · **Access needed:** none — emails and exported files only.

## What's in this kit

| Path | What it is |
| --- | --- |
| `SKILL.md` | The playbook. Load it into your AI agent as its instructions. |
| `demo-data/` | Synthetic emails and exports for a safe dry run. |
| `expected-outputs/answer-key.md` | What a correct run should produce, scenario by scenario. |

**Inputs:** 6 emails; ingredient master, supplier master and directory policy (CSV); TDS, SDS, spec-pack and certificate text files.

**Outputs (drafts for human approval):** Directory review log, proposed master rows and corrections, formulator answers with citations, supplier query drafts.

## Run it in 10 minutes

1. Unzip this kit into a folder.
2. Open your AI agent (Grok Bot or any LLM agent that can read files).
3. Paste this prompt and attach or point it at the folder:

```
You are running the "R&D Ingredient Directory" agent kit. Read SKILL.md and follow it exactly.
Process every file in demo-data/. Produce the outputs SKILL.md lists as drafts only.
Do not send anything. End with the tracker table and a list of items needing human approval.
```

4. Compare the agent's drafts with `expected-outputs/answer-key.md`.
5. When the demo looks right, swap `demo-data/` for your own exports (masked) and run again.

## Scenarios covered

| Scenario | What a correct run does |
| --- | --- |
| New ingredient, incomplete pack | Propose a row only; do not add it to the approved list; request missing documents and a verified CAS |
| Vegan / origin conflict | Flag TDS vs SDS vs master; do not list the grade as vegan approved |
| Expired Halal certificate | Flag as expired; exclude from clean approved lists; request the renewal |
| Formulator: vegan allergen-free emulsifiers | List only clean SIGNED_OFF matches, with citations; lead must confirm |
| Formulator: soy lecithin in an allergen-free concept | Do not recommend; cite the soy allergen; do not approve use |
| Formulator: leave-on preservative for India and EU | List clean vegan candidates and flags; do not set a use level or clearance |

## Rules that never change

- Draft only. A named person approves and sends every message and posts every entry.
- No system writes. The agent never posts, pays, or changes master data.
- Mask bank accounts, PAN and personal data to what the answer needs.

Part of the free AI-powered GCCs agent kits. See `START-HERE.md` in the all-kits pack.
Free to use, provided as-is, without warranty. Not tax, legal or accounting advice.
