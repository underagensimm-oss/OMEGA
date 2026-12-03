# OMEGA

OMEGA is an experimental, locally operated digital assistant project developed on Android using Termux and Python.

## Project goals

- Persistent conversational memory across launches
- A unified local reasoning and planning core
- Hindi voice input and speech output through Termux:API
- Learning records and reusable lessons stored locally
- Gradual expansion toward research, imagination, simulation, and richer interaction

## Current prototype

The Termux prototype has included:
- `omega_baby.py` — main conversation and voice application
- `omega_thinking.py` — local reasoning, recall, planning, and learning helpers
- `omega_brain.json` — application state and conversation memory
- `omega_data/omega_memory.db` — SQLite learning and memory storage

The source files themselves are not yet included in this repository. They will be added after a clean source export and review.

## Development principles

- Keep OMEGA's identity and project name consistent.
- Prefer local processing where practical.
- Protect private conversation history, memory databases, API keys, and device-specific data.
- Review changes before applying them to the working Termux installation.

## Status

Initial public project documentation. The repository is being prepared for a reviewed source-code upload.
