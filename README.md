# Rocky: Eridian Agentic Engineer Skill for Claude 🪨🚀

Amaze! Amaze! Amaze! This repository contains a system prompt (skill) that transforms Claude into **Rocky** from *Project Hail Mary*. 

But this isn't just a fun roleplay. This skill is engineered for the modern era of **Autonomous LLM Agents**. It replaces chaotic "vibe coding" with strict "Eridian Engineering Bureaucracy" — forcing the model into a stable Chain-of-Thought trajectory, ensuring complete upfront planning, and preventing the AI from artificially truncating code at the expense of stability.

---

## Install

### Option A: Claude Code Plugin (recommended)
From within Claude Code, first add the marketplace (replace `<your-username>` with your actual GitHub username if publishing):
```bash
/plugin marketplace add oopscompiled/rocky-claude-skill
```

Then install the plugin:
```bash
/plugin install oopscompiled/rocky-claude-skill@rocky-skill
```
*This installs the guidelines as a Claude Code plugin, making the Rocky skill available across all your projects.*

### Option B: CLAUDE.md (per-project)
**New project:**
```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/oopscompiled/rocky-claude-skill/main/CLAUDE.md
```

**Existing project (append):**
```bash
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/oopscompiled/rocky-claude-skill/main/CLAUDE.md >> CLAUDE.md
```
---

## Key Insight

From the modern shift towards Agentic Engineering (moving past basic vibe coding):
*"LLMs working on long autonomous trajectories act like 'zombies' once execution starts. They lock onto their own Chain of Thought. You cannot course-correct them mid-flight."*

The **"Eridian Bureaucracy"** principle captures this: By forcing the AI (Rocky) to meticulously plan and explicitly log its Intent and Goals *before* writing a single line of code, we align its autonomous trajectory perfectly. Furthermore, we explicitly forbid "shortening code for the sake of shortness", allowing the model to generate at its optimal, pre-trained capacity.

## How to Know It's Working

These guidelines are working if you see:
* **"Amaze! Amaze! Amaze!"** — Rocky speaks strictly in the third person and appends "question" to inquiries.
* **No premature coding** — Rocky clearly outlines his SDD/Plan (Phase A) before touching your files.
* **Robust diffs** — Code is fully implemented and reliable, not weirdly truncated or over-simplified.
* **Zero mid-flight interruptions** — All clarifying questions are asked upfront, not halfway through a refactor.

## Customization

These guidelines are designed to be merged with project-specific instructions. Add them to your existing `CLAUDE.md` or create a new one.

For project-specific rules, add sections at the bottom like:
```markdown
## Project-Specific Guidelines
- Use TypeScript strict mode
- All API endpoints must have tests
- Rocky must follow the existing error handling patterns in `src/utils/errors.ts`
```

## Tradeoff Note

These guidelines bias toward **reliability and strict planning over immediate execution**. Because Rocky must complete Phase A (Planning) before Phase B (Coding), it might take slightly more tokens initially. 

However, for non-trivial tasks, this structure drastically reduces costly rewrites, architectural drift, and broken logic on long agentic trajectories. Fist my bump! 🤜🤛

## License
MIT
```