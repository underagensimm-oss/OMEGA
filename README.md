# OMEGA

OMEGA is an experimental, locally operated digital assistant project developed on Android using Termux and Python.

The goal is one coherent local assistant mind with persistent memory, contextual reasoning, planning, learning, imagination, and natural Hindi/Hinglish interaction. The roadmap prioritizes reliable thinking and conversation before advanced skills, avatar, camera, or other presentation features.

## Project goals
- Consistent OMEGA identity, context-sensitive tone, and no forced “newborn” introduction
- One unified local mind rather than disconnected personalities or remote services acting as the thinker
- Persistent, user-controlled memory and contextual recall across launches
- Learning from experience and reusable lessons
- Planning, future-oriented simulation, and imagination
- Hindi/Hinglish text and voice interaction
- Optional user-enabled online research with pause/resume controls
- Later optional avatar, richer voice interaction, and camera with explicit permission
- Gradual addition of coding, mathematics, science, and other skills

## Prototype components identified
A prior Termux audit identified:
- omega_baby.py — main conversation and voice application
- omega_thinking.py — local reasoning, recall, planning, and learning helpers
- omega_brain.json — private application state and conversation memory
- omega_data/omega_memory.db — private SQLite learning and memory storage

The actual Python source has not yet been safely uploaded. This inventory is not a claim that the current source has been re-tested.

## Documentation
- [Product roadmap](ROADMAP.md)
- [Architecture principles](docs/ARCHITECTURE.md)
- [Implementation plan and acceptance checklist](docs/IMPLEMENTATION_PLAN.md)
- [Current project status](docs/PROJECT_STATUS.md)

## Development principles
- Keep the project name OMEGA.
- Prefer local processing for the core mind.
- External services may be optional tools, not silent replacements for OMEGA's reasoning.
- Keep private personal memory and device data on the user's device.
- Review, test, and approve code changes before applying them.
- Mark features implemented only after inspecting code; mark them verified only after testing.

## Privacy
Never commit API keys, tokens, credentials, personal conversation history, private memory files, SQLite databases, journals, logs, backups, or device-specific exports. The .gitignore includes common exclusions, but every upload must still be reviewed manually.

## Status
Public project documentation and roadmap. Actual source-code release is pending a clean Termux export and review.
