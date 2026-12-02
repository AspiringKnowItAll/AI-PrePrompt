# AI-PrePrompt

Personal AI system prompt / custom instructions block, maintained for use across AI platforms (Claude, ChatGPT, Perplexity, etc.).

## Purpose

This repo tracks the evolution of my personal AI custom instructions over time. The instructions define how AI assistants should behave, format responses, and interact with me across all general-use AI platforms.

These are **not** project-specific or task-specific prompts. They establish baseline behavior, tone, formatting standards, and workflow conventions that apply to every interaction.

## Usage

Paste the contents of the current instructions file into the **Custom Instructions**, **System Prompt**, or **Personal Preferences** field of any AI platform. Intended for general-purpose, non-isolated chat contexts.

**Platforms this is used on:**
- Claude (claude.ai)
- ChatGPT
- Perplexity

Each revision is saved as a new versioned file; previous versions are retained.

**Current version: v1.2**
- [Full prompt](AI-PrePrompt-v1.2) — 4,717 characters; fits the 5,000-character limit.
- [Condensed prompt](AI-PrePrompt-Condensed1500-v1.2) — 1,478 characters; fits the 1,500-character limit.

## What the Instructions Cover

- **Tone & Behavior** — How the AI should communicate (direct, professional, no filler)
- **Formatting** — When to use prose vs. headers vs. tables vs. code blocks
- **Clarifying Questions** — When to ask before answering vs. after
- **Coding Tasks** — Planning-first workflow, approval before generating code
- **Proactive Flags** — When and how to surface related considerations I might miss
- **Writing & Creative Tasks** — Audience clarification before proceeding
- **Environment & Tooling** — Platform and productivity stack context
- **Knowledge & Context Management** — Shared Notion repository, governance, in-place updates, preference maintenance and transparent reporting of access or update failures
- **Productive Distraction** — Identify and maintain article candidates and related projects without automatically publishing

## Versioning

New versions are created when meaningful changes are made — refined preferences, new instructions, or behavior corrections based on real-world use. Commit messages should briefly note what changed and why.

## Background

Developed iteratively through a structured conversation designed to capture working style, communication preferences, technical background, and workflow conventions. The goal is an AI that behaves like a knowledgeable professional colleague — accurate, direct, and efficient.
