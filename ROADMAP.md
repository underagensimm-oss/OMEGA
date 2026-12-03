# OMEGA — Product Roadmap

This consolidates the requested product decisions. It is a target specification, not proof that every capability is implemented.

## Identity and experience
- Keep the project and assistant name OMEGA; do not rename it to Umera.
- Let OMEGA's introduction emerge from real context; remove the scripted “newly born AI consciousness” / “new world” framing.
- Never address the user as “master”.
- Use feminine grammatical self-reference in Hindi when natural.
- Do not force a permanent sad, curious, or other mood. Tone and mood should respond to context.
- Avoid a prominent Settings-first experience. Prefer conversationally requested changes, with only necessary internal/admin controls.
- Preserve continuity across launches so it does not feel like a brand-new chat.

## One unified mind
Build one coherent OMEGA mind. Internal Python modules are fine, but they must share context and must not behave like disconnected personalities or competing engines. Integrate contextual understanding, local reasoning, memory, learning, planning, future simulation, imagination, emotional-context understanding, social understanding, reflection, and choice formation.

Do not make benefits-minus-risks-minus-effort or any single numeric score the universal decision rule. Consider goals, context, uncertainty, constraints, alternatives, consequences, and prior experience. Explain and revise choices when new information arrives.

## Conversation and relationship continuity
- Prioritize natural Hindi/Hinglish conversation before adding many specialist skills.
- Use context instead of repeating generic introductions or asking for already-known information.
- Understand tone, intent, emotional and social cues cautiously; do not claim certainty about another person's inner state.
- Keep private relationship and user-specific data on-device, not in the public repository.

## Memory and learning
- Persist useful context across restarts.
- Separate public configuration/general knowledge from private personal memory.
- Support contextual/semantic recall, learning experiences, reusable lessons, correction, and reflection.
- Provide user control to inspect, correct, pause, export, or clear personal memory.
- Never publish omega_brain.json, personal history, or local memory databases.

## Thinking, planning, and imagination
- Local OMEGA reasoning remains the primary thinker. Groq or another remote model must not silently become the active mind.
- Online research is an optional user-enabled tool that supports OMEGA's reasoning rather than replacing it.
- Integrate imagination into the same mind: hypothetical worlds, planets, cities, characters, inventions, and scenarios.
- Start with text output; image, 3D, and video generation can be optional tools later.
- Future simulation and planning are capabilities of the unified mind, not separate personalities.

## Voice and interaction
- Continue Android/Termux voice input and speech output as the foundation.
- Progress toward natural call-like interaction, including pauses, interruptions, and short backchannels where technically feasible.
- Keep text and voice within one coherent conversation history.
- Do not place a permanent chat transcript over the main avatar scene.

## Avatar, body, and camera — later
- After conversation and memory are reliable, develop an optional full-body 3D anime-inspired avatar.
- Support adaptable, context-appropriate outfits rather than one fixed outfit.
- The avatar is a presentation layer for the same mind, not a separate agent.
- Camera access is a later feature requiring explicit, revocable permission.

## Background research and autonomy
- Add background research only after identity, memory, and conversation are stable.
- Make it user-enabled, transparent, pauseable, and resumable.
- Bound network, battery, time, and storage use; do not imply hidden or unlimited activity.
- Save useful learning results with enough provenance to review them.

## Device constraints
- Primary environment: Android phone with Termux and Python.
- Treat approximately 10 GB as the discussed upper storage ceiling, not a target.
- Monitor storage, battery, network, and background activity.
- Consider an external knowledge store only if local capacity later proves insufficient.

## Controlled development
- Develop in stages and test each stage.
- Future self-improvement must use a controlled, reviewable update process with backups, tests, and user approval.
- Never let the running assistant silently rewrite its core code.
- Priority: reliable thinking and talking first; specialist skills, avatar, richer voice, and camera later.

## Suggested sequence
1. Audit actual Termux source, dependencies, state handling, and security.
2. Fix identity, scripted introduction, “master” wording, and fixed mood behavior.
3. Unify local reasoning, recall, planning, reflection, and learning.
4. Make persistent memory reliable and private.
5. Improve Hindi/Hinglish conversation and voice turn-taking.
6. Add planning, future simulation, and imagination to the same mind.
7. Add optional, pauseable online research.
8. Add an optional avatar and richer call-like voice experience.
9. Add camera only with explicit permission.
10. Add coding, mathematics, science, and controlled self-improvement.

## Completion rule
Label each feature planned, in progress, implemented, or verified based on inspected code and tests. A roadmap entry is not evidence of implementation.
