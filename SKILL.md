---
name: muse-skill-token-cost-optimizer
description: A token cost optimizer agent skill for Muse AI that cuts prompt and context waste without losing answer quality.
---

# Token Cost Optimizer Agent Skill for Muse AI

## Purpose

A token cost optimizer agent skill for Muse AI that cuts prompt and context waste without losing answer quality.

Use it when: Your agent runs burn tokens on repeated context, long outputs, and re-asking settled questions.

It produces: A cost audit: where tokens go, context-trimming rules, output-length defaults, and cheaper-model routing rules.

## Inputs to gather

- Typical tasks and prompt examples
- Monthly budget or quota
- Quality bar that must not drop

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Measure first

Log tokens per task type for a week; find the top three burners.

### 2. Trim context

Summarize history, load files on demand, drop repeated instructions into one skill.

### 3. Right-size output

Default short answers, detail on request; templates instead of free-form repeats.

### 4. Route by difficulty

Cheap/fast model for routine, strong model for judgment; verify with samples.

### 5. Cache and reuse

Reuse research and templates; never re-derive settled facts.

## Output format

A cost audit: where tokens go, context-trimming rules, output-length defaults, and cheaper-model routing rules.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A cost audit: where tokens go, context-trimming rules, output-length defaults, and cheaper-model routing rules.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Never cut safety or verification steps to save tokens.
- Report savings as measured, not promised.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Advanced (Tinggi) tier skill for Muse AI. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
