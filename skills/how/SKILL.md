---
name: how
description: "Use for \"how does X work\", code walkthroughs before changing something, and placement / ownership / layering questions (\"where should this live\", \"which package owns this\", \"is this the right layer\"). Explains subsystem architecture, runtime flow, onboarding mental models. Use why for motivation."
---

# How

Explore the codebase to answer "how does X work?" questions.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

Explore the code yourself when a few files answer the question. When the answer needs a wide read, delegate one read-only subagent that explores and explains in one pass, or explore directly if delegation is unavailable. Either way, write to this brief, and give a subagent the user's question with it:

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. You have read-only access to the codebase.

## 2. Present

Present the explanation. When a subagent wrote it, light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.
