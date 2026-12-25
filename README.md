# Token Cost Optimizer Agent Skill for Muse AI

A token cost optimizer agent skill for Muse AI that cuts prompt and context waste without losing answer quality.

This token cost optimizer is for creators and builders who use Muse AI and need a repeatable workflow instead of a one-off prompt. It solves this problem: Your agent runs burn tokens on repeated context, long outputs, and re-asking settled questions.

**Platform:** for Muse AI  
**Tier:** Advanced (Tinggi)

## What it produces

A cost audit: where tokens go, context-trimming rules, output-length defaults, and cheaper-model routing rules.

## Install

To install this token cost optimizer: copy this folder into your Muse custom-skills directory, keeping `SKILL.md` at the top level; or paste `SKILL.md` into a Muse conversation as instructions. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (typical tasks and prompt examples; monthly budget or quota; quality bar that must not drop), then ask it to run the token cost optimizer workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Daily content office, quota tight.

Output (shortened):

> Context trim rules, template reuse, routing table.

See `examples.md` for three worked examples.

## Guardrails

- Never cut safety or verification steps to save tokens.
- Report savings as measured, not promised.

## FAQ

**Is this token cost optimizer official?** No. It is an independent, MIT-licensed skill for Muse AI, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Viral Hook Angle Finder for Grok](https://github.com/Alkhasyyatulloh/grok-skill-viral-hook-angle-finder)
- [Prompt Library Organizer Skill for Grok](https://github.com/Alkhasyyatulloh/grok-skill-prompt-library-organizer)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
