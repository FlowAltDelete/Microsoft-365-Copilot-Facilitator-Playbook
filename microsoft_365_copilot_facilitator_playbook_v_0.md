# Microsoft 365 Copilot — Facilitator Playbook

**Scope:** What Facilitator can do today (preview) in Microsoft Teams meetings, chats, and Teams Rooms. This is a living list—edit and expand as features light up.

---

## 1) Quick Start (how to turn it on)
- **Scheduled meeting:** In the invite → **Meeting options → Copilot & other AI → Facilitator: On**. Or toggle **Facilitator** on the invite card. During a meeting: **More actions → Turn on Facilitator**.
- **Chats:** Open a 1:1 or group chat → **AI Notes** (top‑right) to enable.
- **Teams Rooms (unscheduled):** Use the room’s **Facilitator QR code** to invite Facilitator and start notes.

> Requirements (high level): Microsoft 365 Copilot license, Teams Public Preview (until GA), **Transcription ON** for meetings, Loop enabled.

---

## 2) Capabilities — Meetings (✅ Verified)
- **Real‑time AI Notes**
  - Generates live notes during the meeting; everyone can view and co‑author.
  - Captures **decisions**, **action items**, **open questions**; continues to update as you talk.
  - Notes live in the **Notes** tab and in **Recap** after the meeting.
- **Meeting Moderation & Flow**
  - Uses the **agenda** (if present) or infers the **goal** to keep the room on track.
  - **Mid‑meeting recap** (halfway) and **wrap‑up recap** before close: highlights decisions and open questions.
  - **Time‑keeping for agenda items** on request (e.g., “Track 10 minutes for Topic 2”).
- **@Facilitator in meeting chat**
  - Ask for a **quick catch‑up**, **current decisions/actions**, or **what’s unresolved**.
  - Ask about the **meeting discussion** or **shared docs**.
  - **Search the web** for relevant facts/links and post back to chat.
- **Post‑meeting follow‑through**
  - Summaries and AI Notes available in **Recap**.
  - Tasks/action items can be assigned in notes; owners can be notified.

---

## 3) Capabilities — Chats (✅ Verified)
- **AI Notes in Chats**
  - Produces a live, shared **summary** of the conversation by topic.
  - Auto‑updates **decisions**, **action items**, **open questions** as the thread evolves.
  - Everyone in the chat sees the same running notes; you can query Facilitator with @mention.

---

## 4) Capabilities — Teams Rooms (✅ Verified)
- **Invite via QR** for ad‑hoc (unscheduled) meetings.
- View live AI notes on the **console**; room participants see Facilitator’s chat interactions.
- Current caveat: only the **QR‑scanner** is fully attributed by name in notes/transcript; others may appear as generic speakers (until updated).

---

## 5) Prompts to Try (meeting chat)
- **Catch‑up:** “@Facilitator give me a 3‑bullet catch‑up and list open questions.”
- **Decisions:** “@Facilitator list decisions made so far and who owns each action.”
- **Time‑box:** “@Facilitator track 7 minutes for ‘Roadmap review’ and alert us at 2 minutes left.”
- **Agenda‑check:** “@Facilitator what’s next on the agenda and are we on time?”
- **Web lookup:** “@Facilitator search the web for Microsoft licensing guidance on Power Automate unattended RPA; drop the link and 2‑line summary.”
- **Wrap‑up:** “@Facilitator final recap: decisions, owners, due dates, and unresolved questions.”

---

## 6) Admin & Governance (what to set once)
- **Enable the Facilitator app** in Teams Admin Center (app permission policies / app setup policies).
- **Meeting prerequisites:** Transcription ON; Loop experiences enabled.
- **Chat prerequisites:** Allow **AI Notes** in messaging policy.
- **Licensing:** Microsoft 365 base + Teams + **Microsoft 365 Copilot** for initiators (viewing is broader).
- **Storage:**
  - **Meetings:** AI Notes saved as **.loop** files in the initiator’s OneDrive (Meeting folder).
  - **Chats:** AI Notes stored as **messaging data** in Exchange.
- **Compliance highlights:**
  - External/federated users can’t use AI Notes (and external meetings aren’t supported).
  - Scheduled meetings only (no channel meetings, instant meetings, or plain calls).
  - Single‑language note generation; language must match spoken language.
  - Some Purview/eDiscovery/retention label behaviors are limited for AI Notes/attachments.

---

## 7) Limits & Gotchas (keep handy)
- **Only organizers/presenters on desktop/web** can toggle Facilitator during a meeting; mobile can view.
- **If transcription is turned off**, AI Notes pause until transcription is back on.
- **External chats/meetings:** not supported for AI Notes.
- **Teams Rooms:** Windows supported now; Android rollout follows. QR‑scanner attribution caveat (for now).
- **Security/labels:** Sensitivity labels aren’t inherited into AI Notes; meeting “prevent copy/paste” and watermarks don’t apply to AI Notes.

---

## 8) Preview Behaviors (Observed — undocumented / subject to change)
- **Absent‑invitee @mention (meeting chat moderator cue)**
  - **What happens:** If someone who was invited but is **not present** is referenced repeatedly (name or role), Facilitator can post an **@mention** in Meeting chat to pull them in / notify them.
  - **Where it appears:** **Meeting chat** (not just AI Notes).
  - **Prereqs:** Scheduled meeting; Facilitator **On**; **Transcription On**; **internal** attendees.
  - **Not supported:** Channel meetings, instant meetings/calls, external/federated attendees.
  - **How to reproduce:**
    1) Schedule a meeting with an approver invited but not attending.
    2) Turn on Facilitator and transcription.
    3) During discussion, refer to them by **name or role** several times in close succession (e.g., “Alice should approve X”, “We need Alice’s sign‑off”).
    4) Watch the **meeting chat** for Facilitator’s nudge/**@mention** to pull them in.
  - **Status:** **Field‑verified in preview** (behavior and thresholds may change).

## 9) Change Log
- **v0.2 (Aug 25, 2025):** Added preview behavior **Absent‑invitee @mention** and a reproducible test recipe.
- **v0.1 (Aug 25, 2025):** Initial capability map and prompts.

---

## 10) Parking Lot (to validate/add later)
- Any new moderator cues (e.g., speaker balance prompts, structured turn‑taking)?
- Deeper task hand‑off integrations (Planner/To Do sync specifics).
- Expanded multi‑language support and Android Teams Rooms parity.

