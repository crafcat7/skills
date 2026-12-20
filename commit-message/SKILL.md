---
name: commit-message
description: Use when the user asks to write, rewrite, or review a commit message. Produces a concise English title describing what changed, a short body explaining why, and a Signed-off-by trailer from the repository's effective Git identity.
---

# Commit Message

Write a concise English commit message with a title that says what changed and a body that explains why. End with a sign-off taken from the current repository's Git configuration.

## Workflow

1. Work from the staged diff: inspect `git diff --cached --stat` and `git diff --cached`. If nothing is staged, inspect the working tree only when the user asks or confirms. Read linked issues or other context only when needed to understand intent.
2. Identify the main change and its reason from the diff and supplied context. If the reason is unclear, ask a focused question instead of inventing one.
3. Read the effective identity from the target repository with `git config --get user.name` and `git config --get user.email`. Use both values exactly as configured. Local repository settings override global settings. If either value is missing, do not invent it or add a partial trailer; tell the user which setting needs to be configured.
4. Write the message in this format:

   ```text
   <Title>

   <Why>

   Signed-off-by: <user.name> <user.email>
   ```

5. Check the result against the rules below.

## Title

- Use one concise English line that describes what changed.
- Use the imperative mood, capitalize the first word, and omit the final period.
- Aim for 50 characters or fewer and do not exceed 72.
- Be specific: "Preserve drafts when the session expires" rather than "Improve editor behavior".
- Do not add a type prefix, scope, or emoji. Use the required sign-off below, and add other footers only when the user or an upstream repository's explicit rules require them.

## Body

- Leave one blank line after the title.
- Explain why the change is needed: the problem, motivation, constraint, or expected benefit. Mention the new behavior or implementation only when needed to explain the reason.
- Do not repeat the title or list changed files.
- Stay brief: usually one to three sentences. A complex change may need more; clarity of the reason matters more than a fixed sentence count.
- Wrap long lines at about 72 characters.

## Sign-off

- End with exactly one trailer in this form: `Signed-off-by: Name <email>`.
- Get both the name and email from the target repository's effective Git configuration as described above. Never copy them from another repository, an existing commit, an environment variable, or memory.
- Place the trailer after the body, separated by one blank line. If the draft already contains a `Signed-off-by` trailer, normalize it to the configured values rather than adding a second one.

## Boundaries

- Always write the title and body in English.
- Follow an upstream repository's explicit commit rules when the user is contributing there; otherwise use the defaults above.
- Base the message only on evidence; never invent issue references, user impact, or motivation.
- Output only the final message, ready to copy, with no commentary, labels, or alternatives.
- Do not stage files, commit, or rewrite history unless the user explicitly asks.
