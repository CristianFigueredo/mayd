# mayd

Let an AI agent free up disk space, safely.

## Why

AI is already good at freeing disk space. What is missing is confidence that it will not delete
something it shouldn't, and there is no harness that provides it. mayd is that harness.

The agent decides what looks reclaimable. mayd decides what is actually allowed to go, and keeps
it reversible until you commit.

## Rules

- Dry run by default. Deleting is a separate, explicit step.
- Allowlist only. Unknown paths get reported, never touched.
- No symlink traversal, no leaving the declared scope.
- Deletions are staged and undoable.
- Every run leaves a report of what was freed and why it was safe.

## Usage

Should be one command or one sentence. Probably both a CLI and an agent skill over the same core.

It should also be able to run on a schedule, daily or weekly, so disk never fills up in the first
place. Unattended runs stick to the highest confidence categories and keep staged deletions around
longer.

## Stack

TypeScript. Everything else is open until the shape is clearer.

## Status

Nothing built yet. This README is the spec.
