# Flocci Calendar

**Own the schedule. Keep the meeting moving.**

![Cover](cover.png)

Flocci Calendar replaces disconnected calendar grids, external video links, and scattered meeting notes. Plan across five views, launch browser-based live rooms with zero-account guest links, and turn meeting transcripts into decisions and action items.

- **Live App:** [https://calendar.flocci.in](https://calendar.flocci.in)
- **Live Documentation (GitHub Pages):** [https://heyafsar.github.io/flocci-calendar/](https://heyafsar.github.io/flocci-calendar/)
- **Flocci Ecosystem:** [https://flocci.in](https://flocci.in)
- **Plans & Pricing (Free to Start):** [https://account.flocci.in/plans](https://account.flocci.in/plans) (includes 1,000-credit founder gift and 500 free monthly credits)
- **Built as an alternative to:** Google Calendar, Calendly, Zoom

---

## Showcase

![Showcase](hero.png)

---

## A Day Inside Flocci Calendar

**Before Flocci Calendar:**
It is 11:28 AM. Your sprint planning starts in two minutes. You check Google Calendar for the slot, click a pasted Zoom link that asks you to update a desktop client, hunt through Slack for the agenda doc, and open a separate notes app to jot down who owns what. An external contractor never got the calendar update because they sit outside your workspace. Two days later, nobody remembers what was decided, and the due dates discussed on the call never made it onto anyone's schedule.

**After Flocci Calendar:**
At 8:45 AM, you open `https://calendar.flocci.in` and review your week across **five calendar views** (Day, Week, Month, Agenda, and Timeline). You see a due-date block linked directly from a **Flocci Projects** issue, sitting alongside your focus blocks and team standup.

At 11:29 AM, you click **Join** directly on the Sprint Planning event card in the Meetings view. A browser-based live room opens instantly with zero external downloads. Your external contractor clicks their guest share link and joins straight from their browser with no account required. Inside the room, the agenda, live threaded chat, participant presence, and shared notes live side by side.

When the call wraps up at 12:00 PM, you run **Flocci Intelligence** on the meeting transcript. Within seconds, it extracts a crisp summary, key decisions, owned action items, and risks, all attached directly to the calendar event. Any unowned commitments can carry forward into the next meeting agenda or route straight into Flocci Projects. Your schedule, your call, and your follow-through stay in one container.

---

## Exhaustive Functional Guide

### 1. Five Calendar Views & Event Planning
- **Day, Week, Month, Agenda, and Timeline Views:** Switch cleanly between planning horizons without losing filters or context.
- **Color-Coded Categories & Recurrence:** Organize blocks across five built-in event categories with custom reminders, recurrence rules, and rich event notes.
- **Person-Level Cross-Org Invitations:** Invite both internal organization members and external guests. Invitations are person-level facts that appear on a recipient's own calendar even across different Flocci organizations, while preserving each attendee's RSVP status when organizers update the roster.

### 2. Browser-Based Live Meeting Rooms
- **One-Click Join from Event Cards:** Every calendar event can host a browser-based live meeting room (Flocci Connect) with real-time audio/video, participant presence, and a **Join** button right in the Meetings view.
- **Zero-Account Guest Links:** Share a direct room link with external clients, candidates, or contractors. Guests join straight from their browser without creating an account or installing software.
- **Real-Time Room Collaboration:** Keep the meeting agenda, live room chat, and shared notes attached directly to the event.

### 3. Meeting Intelligence & Follow-Through
- **AI Transcript Analysis:** Powered by Flocci Intelligence, turn meeting transcripts or supplied meeting text into structured summaries, decisions, action items, and risks.
- **Agenda & Commitment Continuity:** Carry unowned commitments forward into the next event agenda or turn meeting follow-ups into tracked tasks in Flocci Projects.
- **Declared Context Continuity:** Attach verified objectives and cross-app references directly to event descriptions so every meeting starts with clear purpose.

### 4. Security, Multi-Tenancy & Persona Isolation
- **Strict Tenant Isolation:** Organization calendars and events are enforced at the database layer.
- **Cross-Profile Meeting Access:** External or cross-profile invitees can enter the specific linked meeting room without gaining organization membership or host privileges.

---

## Flocci Ecosystem Perspective

Flocci Calendar is the time, scheduling, and live meeting layer of the **Flocci Work Apps Suite**.

### Sibling Products
- **Flocci Projects (`projects.flocci.in`):** Turn any Projects issue due date into a linked calendar focus block with two-way reference tracking, and push meeting follow-ups straight into sprint tasks.
- **Flocci Library (`library.flocci.in`):** Link meeting agendas, decisions, and retros directly to governed team specs and runbooks.
- **Flocci Notes (`notes.flocci.in`):** Reference personal scratchpad notes on calendar events and graduate rough thoughts into shared meeting prep.
- **Flocci Infinity (`infinity.flocci.in`):** Attach collaborative Infinity workshop boards directly to calendar events so the whole room lands on the same canvas.
- **Flocci Workspaces (`workspaces.flocci.in`) & Flocci Timesheets (`timesheets.flocci.in`):** Calendar serves as the canonical event store for Workspaces Meet (listing upcoming meetings with direct room launch) while Timesheets tracks approved delivery hours.

### Flocci Graph & Flocci Graph Search
- **Live Event Mesh:** Flocci Calendar emits structured `workapps.*` domain events (covering calendar events, objectives, and schedule slots) into the Flocci Graph event mesh.
- **Schedule Continuity:** Projects and other Flocci apps can observe declared schedule context and cross-app links (`cross_links`) within your exact access boundaries.
- **Cross-App Search:** Find calendar events alongside Notes, Library pages, Projects issues, and Infinity boards from one unified search surface.

### Flocci Intelligence
- **Structured Meeting Recaps:** Flocci Intelligence analyzes meeting transcripts and supplied notes to extract summaries, decisions, action items, and risks without forcing you into another third-party note-taker bot.
- **Smart Schedule Planning:** Draft structured meeting plans and agendas directly inside the calendar workflow.

### Unified Flocci Account & Plans
- **One Sign-In, Personal & Org Doors:** Authenticate once via Flocci Identity (`account.flocci.in`) and switch cleanly between personal calendars and organization workspaces.
- **Free to Start:** Core scheduling, all five calendar views, event management, and cross-org RSVPs are free. Metered Flocci credits apply only to AI meeting intelligence, live meeting media, and outbound invitation emails. New accounts include a **1,000-credit founder gift** and **500 free monthly credits** at [https://account.flocci.in/plans](https://account.flocci.in/plans).

---

## Competitor Comparison: Flocci Calendar vs Google Calendar, Calendly & Zoom

| Capability | Flocci Calendar | Google Calendar | Calendly |
|---|---|---|---|
| **Five Planning Views** | Day, Week, Month, Agenda, Timeline | Day, Week, Month, Schedule | Booking links only (no full grid) |
| **Built-In Live Video Rooms** | Native browser rooms, zero-account guest links | Requires external Google Meet / Zoom link | Requires external Zoom / Meet integration |
| **Agenda, Chat & Decisions** | Stored inside the calendar event | Plain description text only | Pre-meeting intake questions only |
| **AI Transcript Summaries & Actions** | Built-in via Flocci Intelligence | Paid Workspace AI add-on tiers | Not included |
| **Two-Way Project Due-Date Blocks** | Native links to Flocci Projects issues | Manual copy-paste | Not included |
| **Cross-App Suite & SSO** | Native SSO across Projects, Library, Notes, Infinity | Google Workspace silo | Standalone scheduling silo |
| **Pricing Model** | Free core scheduling + shared credit wallet | Free basic / per-seat Workspace | Per-seat monthly subscription |

---

## Get Started

Launch **Flocci Calendar** at [https://calendar.flocci.in](https://calendar.flocci.in), read the live showcase at [https://heyafsar.github.io/flocci-calendar/](https://heyafsar.github.io/flocci-calendar/), or manage your plan at [https://account.flocci.in/plans](https://account.flocci.in/plans).
