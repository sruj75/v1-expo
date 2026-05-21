# Intentive Expo App

Intentive Expo is the mobile relationship surface for the Intentive Execution Companion. The app exists to make a proactive agent feel continuous, trustworthy, and easy to return to without turning the experience into a conventional productivity system.

## Language

**Intentive**:
The product experience formed by the mobile app and the remote Execution Companion working together.
_Avoid_: Generic chatbot, productivity app

**Execution Companion**:
The proactive agent that helps the user start, continue, and close important commitments through conversational support.
_Avoid_: Chatbot, task bot, fake-autonomy agent

**Mobile Surface**:
The Expo app that presents the relationship, conversation, agent state, and user controls.
_Avoid_: Agent runtime, backend, dashboard

**Agent Runtime**:
The remote system where the Execution Companion actually runs.
_Avoid_: Expo agent, in-app agent

**Runtime Adapter**:
The app boundary that sends user messages to the Agent Runtime and receives assistant responses, state, and follow-up events.
_Avoid_: Chat mock, UI service

**Dev Companion**:
A local development stand-in for the Execution Companion used to build and test the Mobile Surface before the real runtime integration is ready.
_Avoid_: Fake product behavior, final agent

**Companion Chat**:
The primary V1 interaction surface: one continuous freeform conversation between the user and the Execution Companion.
_Avoid_: Dashboard, task board, form flow

**Continuity**:
The product quality that makes the companion feel aware of what mattered before and able to carry that forward.
_Avoid_: Generic history, transcript archive

**Memory**:
Durable context the companion can use to improve future timing, phrasing, and follow-through.
_Avoid_: Settings database, hidden profile dump

**Follow-Up**:
A companion-initiated return to an intention, commitment, or open loop that the user has allowed the system to hold.
_Avoid_: Reminder spam, notification blast

**Proactive Loop**:
The cycle where the companion notices or schedules a return, re-enters gently, helps the user take the next step, and cleans up the loop.
_Avoid_: Nagging, streak mechanic

**Agent State**:
The visible product expression of what the companion is doing or ready to do.
_Avoid_: Loading chrome, bot status only

**Boundary Control**:
A user-facing way to pause, defer, correct, forget, or constrain what the companion holds and initiates.
_Avoid_: Preference maze, privacy afterthought

**Follow-Through**:
The outcome of helping the user close the loop they cared about, not merely starting a task.
_Avoid_: Task completion checkbox

## Relationships

- **Intentive** includes exactly one **Mobile Surface** for V1, backed by one remote **Agent Runtime**.
- The **Mobile Surface** presents **Companion Chat** as the primary visible surface.
- The **Execution Companion** runs in the **Agent Runtime**, not inside the Expo app.
- The **Mobile Surface** talks to the **Agent Runtime** through a **Runtime Adapter**.
- The **Dev Companion** implements the **Runtime Adapter** contract for MVP 1 development only.
- **Companion Chat** produces **Continuity** by drawing on **Memory** and prior conversation.
- A **Follow-Up** belongs to a **Proactive Loop** and must have a clear reason, permission boundary, and exit condition.
- **Boundary Controls** constrain **Memory** and **Follow-Ups**.
- **Agent State** is how the **Mobile Surface** makes remote companion activity legible.

## Product Scope

**V1: Relational Chat**

V1 is a single-thread companion chat with visible continuity and gentle proactivity. The home screen is the conversation: no dashboard-first experience, no task grid, no streaks, and no productivity-app scaffolding. The app should feel fast to open, emotionally low-friction, and quietly present.

V1 includes:

- One continuous chat thread.
- A lightweight composer.
- Assistant responses from the remote Agent Runtime.
- Basic local or backend-backed conversation persistence.
- A small visible expression of agent state, initially limited to Available, Thinking, Following up, and Paused.
- Minimal controls for pausing, deferring, or rejecting follow-ups.
- Early continuity cues such as remembered context or an inline "remembered" event when appropriate.

V1 deliberately delays:

- Dashboards.
- Complex task boards.
- Streaks.
- Multi-agent views.
- Calendar-heavy planning.
- Elaborate onboarding flows.
- A full end-user memory editor.

**V1.5: Proactive Loop**

V1.5 introduces explicit follow-up objects and context-aware check-ins. The companion can return because something mattered, and the UI should make the reason understandable without making the user manage a reminder system.

V1.5 includes:

- Follow-up creation with what, why, when, tone, user permission, and exit condition.
- Gentle re-entry messages.
- Deferral and cancellation.
- Cleanup of stale follow-up residue.
- A clearer boundary model for what the companion may initiate while the app is closed.

**V2: Autonomous Agency**

V2 expands from companion chat into autonomous support. The companion may monitor, plan, coordinate, and act through tools, but every action must remain capability-honest and user-legible.

V2 includes:

- Tool-backed actions.
- Richer proactive monitoring.
- Deeper memory inspection and correction.
- More explicit consent and audit surfaces.
- Coordination across external systems.

## MVP Sequence

**MVP 1: Chat Shell**

Build the single conversation surface, message bubbles, composer, assistant response flow, and basic persistence. MVP 1 may use a **Dev Companion**, but the app code should speak through a **Runtime Adapter** shaped around the real Google Cloud **Agent Runtime**.

**MVP 2: Continuity**

Use conversation summaries or memory snippets to shape future replies. Keep this mostly hidden, but allow lightweight continuity cues.

**MVP 3: Follow-Up Objects**

Let the companion create and later surface natural-language follow-ups with reason, timing, tone, permission, and exit condition.

**MVP 4: Boundaries**

Let the user say "not now," "pause check-ins," "do not remind me," "forget that," or "change how you check in" without leaving the chat-first experience.

## Example Dialogue

> **Dev:** "Should the app open to a dashboard of tasks and reminders?"
> **Domain expert:** "No. V1 opens to **Companion Chat**. Structure can appear inside the conversation when it helps **Follow-Through**, but the app should not feel like a productivity dashboard."
>
> **Dev:** "Can the Expo app run the autonomous companion directly?"
> **Domain expert:** "No. The **Execution Companion** lives in the remote **Agent Runtime** on a Google Cloud virtual machine. The Expo app is the **Mobile Surface**."
>
> **Dev:** "What makes Intentive different from ChatGPT?"
> **Domain expert:** "**Continuity** and the **Proactive Loop**. The product should remember what mattered and return gently when a loop is worth closing."

## Flagged Ambiguities

- "Agent in the app" is ambiguous. Resolved: the **Execution Companion** does not live in the Expo app; it lives in the remote **Agent Runtime**.
- "ChatGPT-like" is only a surface analogy. Resolved: **Companion Chat** is the V1 UI pattern, but the product differentiation is **Continuity**, **Follow-Up**, and the **Proactive Loop**.
- "Task completion" is too narrow. Resolved: Intentive optimizes for **Follow-Through**, meaning outcome-based loop closure rather than merely starting or checking off a task.
- "Mock agent" could imply throwaway product behavior. Resolved: MVP 1 can use a **Dev Companion**, but only behind the same **Runtime Adapter** boundary expected for the real **Agent Runtime**.
