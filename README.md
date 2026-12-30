# Multimodal Rag Document Grounding Skill for Gemini

![Animated demo](demo.gif)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A multimodal RAG document grounding skill for Gemini that grounds RAG answers in document pages, tables, and figures with visual citations.

This multimodal RAG document grounding is for creators and builders who use Gemini and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable multimodal RAG document grounding workflow instead of improvising each time.

**Platform:** for Gemini  
**Tier:** Intermediate (Sedang)

> Independent project for Gemini. Not official and not endorsed by Gemini.

## What it produces

A complete multimodal RAG document grounding deliverable: page-level indexing with figure/table tags; retrieve text plus visual evidence; answer with page/figure citations; uncertainty flags for unreadable scans; eval questions with known pages.

## Install

To install this multimodal RAG document grounding: paste `GEM.md` as the system instruction when creating a Gem for Gemini, or as the first instruction in a Gemini chat, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (documents with tables/figures; questions to answer; citation format needs; languages en/id), then ask it to run the multimodal RAG document grounding workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Manual Q&A with figures.

Output (shortened):

> Grounded answers, pages.

See `examples.md` for three worked examples.

## Guardrails

- Never cite a page you did not retrieve.
- Mark OCR uncertainty honestly.

## FAQ

**Is this multimodal RAG document grounding official?** No. It is an independent, MIT-licensed skill for Gemini, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [3D Game Scene Direction Brief Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-3d-game-scene-direction-brief)
- [Long Horizon Task Checkpointing AI Agent Skill](https://github.com/Alkhasyyatulloh/ai-agent-skill-long-horizon-task-checkpointing)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
