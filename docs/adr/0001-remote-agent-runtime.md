# Remote Agent Runtime

The Intentive Expo app is the mobile relationship surface, not the place where the autonomous agent lives. The Execution Companion runs in a remote Agent Runtime on a Google Cloud virtual machine, while the Expo app renders the conversation, continuity cues, agent state, and user boundary controls. This keeps mobile UI concerns separate from proactive wake-ups, tool access, follow-up scheduling, and long-running autonomy.

**Consequences**

- The app must make remote agent state legible instead of pretending all intelligence is local.
- Offline behavior should be treated as a product decision, not assumed from the Expo client.
- Capability honesty matters in the UI: the app should not imply the companion read, acted, or scheduled something unless the remote runtime actually did.
