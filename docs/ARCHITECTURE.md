# OMEGA — Architecture and Design Principles

## Intended logical layers
1. Interface: text, Termux voice input/output, and later optional avatar.
2. Conversation/context manager: current turn, relevant history, approved preferences, and continuity.
3. Unified mind core: local reasoning, context interpretation, reflection, planning, and choice formation.
4. Memory and learning: private persistent memory, contextual recall, experiences, and reusable lessons.
5. Imagination and simulation: hypothetical scenarios, creative worlds, invention, and future planning.
6. Capability adapters: optional research and later media generation or specialist skills. Adapters provide tools; they do not become the mind.
7. Safety/resource controller: permissions, pause/resume, resource limits, backups, and reviewed updates.

## Local-first
Local OMEGA reasoning is the primary decision-maker. A remote model or API must not silently replace it. Any optional external service should be explicit, task-limited, and kept separate from private memory unless sharing is authorized.

## Memory boundaries
Private personal memory belongs on the user's device. Public repository content may include schemas and synthetic examples. Never commit real conversations, omega_brain.json, SQLite memory databases, journals, logs, credentials, tokens, or device-specific paths. Memory should be inspectable and controllable by the user.

## Decision-making
Do not use one hard-coded score as the universal decision rule. Consider goals, context, constraints, uncertainty, alternatives, consequences, and prior lessons. State uncertainty and revise choices when new information arrives.

## Mood and social understanding
Mood is contextual state, not a permanent default. Tone should respond to the interaction. Interpret emotional and social signals cautiously.

## Background activity
Research and background tasks must be opt-in, pauseable, bounded, and visible. Respect device resources; do not imply hidden or unlimited autonomy.

## Update integrity
Self-improvement is a future capability, not permission for uncontrolled self-modification. Code changes must be reviewable, tested, backed up, and approved before deployment.

## Implementation evidence
A prior audit identified prototype files omega_baby.py, omega_thinking.py, JSON state, and SQLite learning storage. Actual current source has not yet been safely uploaded and re-inspected here. This document describes intended architecture, not a verified map of current code.
