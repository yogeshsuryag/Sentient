# Sentient

**[Try the interactive demo](https://yogeshsuryag.github.io/Sentient/)** · [Product vision](VISION.md) · [Features and acceptance criteria](FEATURES.md)

Sentient aims to make Android feel like an AI-native operating system. Its launcher puts the **Sentient Surface** on Home, where dynamic cards use on-device memory to prepare the next useful action before you ask.

Your friends settle on the 8:40 show. Your calendar is clear, and the cinema is a short detour on the way home. The Surface puts the showtime, price and **Book 1 seat** button beside the conversation.

**Current status** · Interactive browser prototype. Events and outcomes are scripted. The demo never reads your phone, sends messages or makes purchases. There’s no Android build yet.

<p align="center">
  <img src="docs/images/arjun.png" width="32%" alt="Arjun’s Surface shows the agreed film, venue, price and booking action alongside his commute.">
  <img src="docs/images/maya.png" width="32%" alt="Maya reviews a prepared reply to Nora after a cancellation frees up the afternoon.">
  <img src="docs/images/lena.png" width="32%" alt="Lena’s Surface shows her flight, the missing investor figures and the remaining sleep window.">
</p>

## Try the prototype

Open the [demo](https://yogeshsuryag.github.io/Sentient/) in a browser window wider than 1080 pixels to see the presenter controls. Choose a person, then select **Play demo** or **Next beat**. You can also trigger individual changes under **Context inputs**.

| Person | Try this | Watch what changes |
| --- | --- | --- |
| Arjun | **Film group confirms 8:40** | A booking card appears. Open it to see how the group chat, calendar and route fit together. |
| Maya | **Client review cancels** | The afternoon brief changes. Open Nora’s card to inspect the prepared reply. |
| Lena | **Investor asks for plan split**, then **Cofounder follows up** | Two requests from different apps update one investor packet. The card identifies the missing figures. |

On smaller screens, tap a card for details or swipe between pages. To run the demo offline, open [POC.html](POC.html) from a local checkout in a browser. No setup is required.

## What we’re building

**One plan across apps.** With permission, Sentient learns from conversations, app activity, files and device state. Most observations produce no event. A meaningful change can update a plan without adding a card or interrupting you.

**A glance or a few taps.** Most everyday tasks should take a glance or at most four or five taps, including handoffs. Cards expand into tools, preserve edits and recede when the work is done. Search brings back apps, indexed files and past plans.

**On-device intelligence.** Transcription, search, memory, reasoning and interface generation stay on the phone with no cloud fallback. You can pause ambient listening, see why a card appeared, correct a memory or forget a situation. Connected services receive only what an authorized action requires.

**Approval at the point of action.** Sentient can prepare a reply or booking automatically. Sending, booking and spending always require a tap on the final details. If those details change, approval starts over. Opening another app never counts as a completed transaction.

The [first complete experience](FEATURES.md#first-complete-experience) we’re working toward is an editable reply that suggests a time you can actually make, using a real incoming message, calendar availability and travel time.
