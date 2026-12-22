# Vision

`Sentient` exists so that a phone understands its user's context, anticipates a need and prepares the interface to meet it before the user asks.
It delivers an AI-native operating system experience on Android through the Sentient Surface, the primary interface on Home.
It adapts to each person through observed context, memory, preferences and feedback.
It owns exactly one thing - a continuous understanding of the user's situation that determines what the phone presents and prepares across apps.

## Most context produces no event

Sentient observes permitted app activity, device state and conversations, including phone calls where access is available.
Ambient listening starts by default after permission and setup, can be paused immediately and discards raw audio after local transcription by default.
An observation becomes an event only when it adds, changes or contradicts evidence relevant to a situation, a learned pattern or an action outcome.
Sentient filters noise and merges duplicates before creating events.
Each event records what changed, when it occurred, its source, the people or items involved, supporting evidence and confidence.
The event distinguishes direct observations from inferred intent, and speech with uncertain attribution requires corroboration.
Observed content never grants permission to act.

## Situations and memory persist independently of cards

Sentient links events by intent and timing and keeps unrelated requests from the same person separate.
A situation tracks evidence, confidence, constraints, pending actions and confirmed outcomes whether it has zero, one or several visible cards.
New evidence invalidates stale proposals, and completion in a connected app retires the corresponding action.
Raw observations expire after about seven days without deleting original files.
Longer-lived memories retain a minimal dated explanation and support inspection, correction, expiry and deletion.
Forgetting a situation removes derived memories and search entries and prevents retained observations from immediately recreating it.

## Attention follows expected usefulness

An event can update understanding without producing a card.
Sentient weighs relevance, confidence, novelty, urgency and interruption cost before presenting a change.
When evidence is insufficient, it stays quiet unless one focused choice can resolve the uncertainty and advance a useful action.
Interruptions require a material loss of usefulness if delayed.
Dismissal hides a suggestion, snoozing defers it, correction revises the evidence and preference feedback changes future ranking.
A material change can justify one renewed warning after dismissal unless explicit preferences or repeated rejection indicate otherwise.
Explanations use only current supporting evidence and update with the proposal.

## The Surface adapts to the situation

The Android launcher composes dynamic widgets and action cards from supported controls and available app capabilities.
Most everyday tasks require a glance or at most four or five taps from the Surface through the outcome, including handoffs.
The Surface provides direct access to locally indexed files and search across permitted content, apps and prior situations.
Search respects current permissions and recovers related files and unfinished work even after a card leaves the Surface.
Cards can expand into interactive tools, share space, regroup and return without losing state.
Users control pins and can keep personal cards on a separate page.

## Design

Every interaction gives immediate feedback, and every visible state change uses a polished, continuous animation with no hard cuts.
Motion connects each control to its result and makes the way back clear.
Transitions remain smooth, interruptible and reversible under rapid input without delaying the next action.
Background updates never move a target under an active gesture, flash an empty screen or overwrite unfinished work.
Layout preserves focus, scroll position, selections and drafts across screen and text sizes, with accessible touch targets and reduced-motion equivalents.
When an interaction or animation choice is uncertain, agents use tools to present two or three named alternatives or working prototypes for the author to choose from.

## Preparation and execution have separate permissions

Sentient prepares actions automatically and rechecks evidence, inputs and capability before execution.
A deliberate tap approves the exact visible terms without redundant confirmation, and any material change requires fresh approval.
Only explicitly enabled routines may run automatically, and sending, booking or spending always require a final tap even within a preset limit.
When direct execution is unavailable, Sentient identifies the handoff and opens the destination with the supported inputs.
It distinguishes handoff, submission, confirmed success, failure and unknown outcome, and checks status before retrying to prevent duplicates.

## Scope

All Sentient processing runs on the phone, including transcription, indexing, search, memory, reasoning and interface generation, with no cloud fallback.
Connected services receive only what an authorized operation requires and never perform Sentient's reasoning.
Sentient runs without root on stock Android and can use optional privileged ADB access through Shizuku.
The Surface remains usable when privileged access or a context source is unavailable.
Sentient may ship native dialer, photos or messaging apps when they fill a specific gap in context or actions for the shared intelligence.
Chat-first interaction, a standalone agent, a fixed dashboard, a notification feed and permanent recording fall outside the product.

A change aligns when it demonstrably improves a decision, reduces interaction cost or preserves reliable user control while satisfying these rules.
A change should be resisted when it collects context without a defined use, adds avoidable steps, disrupts active work, exceeds granted authority or presents inference or unverified results as fact.
