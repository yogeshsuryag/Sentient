# Sentient features

This is the product scope for the Sentient Surface and the personal intelligence behind it.
The [prototype](POC.html) demonstrates intended interactions with scripted data.
The checklist describes desired capabilities, without claiming implementation or live service availability.

## Interaction targets

- [ ] Make the current situation, important changes and time constraints legible at a glance.
- [ ] Complete most everyday tasks in at most four or five taps from the Surface, including required handoffs and confirmations.
- [ ] Allow one deliberate tap to execute a fully specified action when the person can see and approve all material details.
- [ ] Keep Home, app launching, navigation and active controls responsive while context changes or suggestions are being prepared.

## First complete experience

An incoming message and the calendar produce an editable reply with a valid time.

- [ ] Identify the conversation, participants, proposed time and relevant commitments using live, permitted sources.
- [ ] Check availability, duration and travel buffers before suggesting a time. Withhold unsupported suggestions.
- [ ] Update the same card after a follow-up or cancellation. Withdraw an invalid option immediately and preserve personal edits.
- [ ] Show the recipient, exact text and **Send** together. Support inline editing and expanded detail.
- [ ] Send after approval when supported. Otherwise open the right conversation with the draft and identify the handoff.
- [ ] Reflect the actual outcome on the Surface. Unrelated activity can produce no visible change.

## Context and memory

- [ ] Choose, inspect, pause and revoke sources. Show coverage gaps that affect a decision.
- [ ] Use optional privileged ADB access through Shizuku where it improves coverage. Keep Home and ordinary permitted functions usable when that access is missing or revoked.
- [ ] Connect notifications, conversations, email, calendar entries, contacts and reminders to the right people, commitments and deadlines.
- [ ] Learn patterns from app usage and timing, device state, connected accessories, movement, location and travel time.
- [ ] Learn from in-person conversations through the microphone. Enable ambient listening by default after permission and setup, with immediate pause or off and default disposal of processed audio.
- [ ] Learn from phone conversations where permitted and available. Call context remains a product goal.
- [ ] Distinguish observed speech from inferred personal intent. Require corroboration for uncertain speakers and nearby media.
- [ ] Index permitted files, media, notes and shared links locally. Keep results current when items change, disappear or lose access.
- [ ] Understand English first, with Telugu and Hindi in scope. Local translation is acceptable when it preserves meaning.
- [ ] Expire raw observations after about seven days. Retain useful short-term context and longer-lived memories of preferences, routines, relationships, projects and commitments separately.
- [ ] Inspect, correct, expire or delete a dated explanation of a learned pattern even after the original messages expire.
- [ ] Forget a situation, its derived memories and search entries together. Prevent immediate reconstruction from old observations and preserve original files.
- [ ] Run all Sentient processing on the phone, including transcription, translation, indexing, search, memory, reasoning and card generation. Never fall back to cloud processing.

## Event creation

- [ ] Filter noise and merge duplicate observations. Create an event only when evidence changes a situation, a learned pattern or an action outcome.
- [ ] Capture the change, occurrence time, source, people or items involved, supporting evidence and confidence. Separate observed facts from inferred intent.
- [ ] Update memory or an existing situation without requiring a visible card. Treat the decision to interrupt as a separate step.

## Situations and attention

- [ ] Connect related events across apps to one evolving situation. Keep unrelated requests from the same person separate.
- [ ] Track participants, timing, constraints, confidence, conflicts, pending work and confirmed outcomes even when no card is visible.
- [ ] Rank opportunities by relevance, confidence, novelty, urgency and interruption cost. Suppress stale, redundant and low-value proposals.
- [ ] Update the proposal, available controls and explanation together. Show only current evidence, its source and time under **Why this is here**.
- [ ] Show tentative conflicts side by side. When a choice can resolve ambiguity, show the differences and ask only for the missing decision.
- [ ] Interrupt only when waiting would materially reduce usefulness. Allow one renewed warning after a material change and learn when to suppress repeats.
- [ ] Support dismiss, snooze, factual correction and fewer suggestions of a kind. Keep dismissal separate from cancellation and permanent preference changes.

## Sentient Surface

- [ ] Set Sentient as Home on stock Android without root. Find and launch installed apps, retain familiar shortcuts and pin essential controls.
- [ ] Compose a brief, active situations and a look ahead from current context. Adapt the controls as well as the content without requiring a prompt.
- [ ] Group, resize, reorder, expand, retire and restore widgets according to the situation and available space. Keep pins stable and defer movement during touch.
- [ ] Support taps, long presses, expandable details, choices, editable fields, calculations, multi-step tools and settings.
- [ ] Preserve focus, scroll position, drafts and selections across collapse, navigation, interruption and layout changes. Keep invalidated drafts recoverable until used or discarded.
- [ ] Browse indexed files directly from the Surface. Search apps, file names, content and past situations by name or meaning. Open the original source from a result.
- [ ] Recover a past situation with its brief, files, available actions and unfinished work.
- [ ] Offer an optional separate page for personal cards, with user-controlled placement.
- [ ] Support large text, comfortable touch targets, accessible names and reduced motion. Keep all material action details readable before approval.

## Design and motion

- [ ] Give every interaction immediate feedback and animate every visible state change without hard cuts. Keep the origin and destination of each transition clear.
- [ ] Reverse or interrupt transitions during rapid navigation without jumps, overlapping controls, empty frames or lost input.
- [ ] Provide reduced-motion equivalents that preserve feedback, orientation and interaction state.

## Connected apps and execution

- [ ] Let connected apps contribute permitted context and actions to the same personal intelligence. Ship native dialer, photos or messaging apps only where they fill an identified gap.
- [ ] Carry approved details into the destination and reflect confirmed changes back on the Surface. Share only what the authorized operation needs.
- [ ] Validate the current situation, recipient, content, attachment, timing, quantity, total and capability wherever relevant before execution.
- [ ] Require fresh approval for any material change, including a price change within an earlier limit.
- [ ] Suggest learned routines by default. Allow automatic execution only for a routine the person explicitly enables and retain final approval for sending, booking and spending.
- [ ] If direct execution is unavailable, offer an accurately labelled handoff to the closest supported step.
- [ ] Distinguish handoff, submission, confirmed completion, failure and uncertainty. Preserve work and check status before retrying to avoid duplicates.

## Tasks represented in the prototype

| Area | Capabilities | Acceptance condition |
| --- | --- | --- |
| Conversations and schedules | Review a thread, prepare a reply, compare times and open the relevant day. | A busy slot stays unavailable until the conflict clears. |
| Film and event bookings | Match a group plan to nearby venues, showtimes, availability, seat count and current total. | A change to the time, quantity or total invalidates prior approval. |
| Commutes and rides | Show departure windows, traffic, arrival estimates, pickup times and fares. Start navigation or request a ride. | A delay updates the departure window and exposes an impossible arrival time. |
| Project handoffs | Retrieve the requested version, compare files, inspect readiness and share with the right person. | A follow-up updates the existing request. A confirmed handoff retires it. |
| Media and routines | Offer playback based on connected accessories, timing and learned preferences. | Repetition alone cannot enable automatic playback. |
| Appointments and errands | Show visit details, check-in availability, refill reminders and nearby stops. | Time-sensitive controls appear only when usable and pending stops fit the route. |
| Dining and local plans | Sequence nearby activities, compare travel time and reserve a table. | Availability, party size and timing reflect the current plan. |
| Flights and stays | Track departure, terminal, pickup, boarding pass, hotel details and the next commitment after landing. | A destination change updates dependent travel plans. |
| Document and meeting preparation | Compare requests against current files and figures, identify gaps, open supporting material and prepare follow-up drafts. | Related requests converge on one task with current evidence. Drafts remain unsent until approved. |
| Rest and winding down | Show available rest time and reduce lower-priority interruptions. | De-emphasizing unfinished work preserves its actual status. |

## Far-future possibility

Experiment A explores a limited Sentient view over the Android lock screen while Android retains control of authentication.
It sits outside the active feature list.
