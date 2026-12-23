# Tibeb Events

**AI-powered event platform for organizers: event pages, registration, tickets, certificates, and hackathon judging.**

[Website](https://tibebevents.com) · [Portfolio](https://natnaelesk.com)

Tibeb Events helps organizers run an event end to end: bring in sign-ups, review applications, issue QR tickets, check guests in at the door, and hand out verifiable certificates.
I am a co-founder and engineer on the project.

## Contents

- [1. Overview & System Architecture](#1-overview--system-architecture)
- [2. Import Sign-ups and Run the Event](#2-import-sign-ups-and-run-the-event)
- [3. AI Event Setup from One Sentence](#3-ai-event-setup-from-one-sentence)
- [4. Registration Forms](#4-registration-forms)
- [5. AI Assistant with Host Approval](#5-ai-assistant-with-host-approval)
- [6. QR Tickets and Door Check-in](#6-qr-tickets-and-door-check-in)
- [7. Certificates with Verification](#7-certificates-with-verification)
- [Note](#note)

---

## 1. Overview & System Architecture

Organizers often collect registrations in Luma, Google Forms, or spreadsheets, then juggle separate tools for approvals, tickets, door lists, and certificates. Tibeb Events brings those steps into one host workspace built from connected components: forms, reviewers, tickets, check-in, email, and certificates.

**Stack:** Laravel 13 (PHP) · Inertia · Vue 3 · TypeScript · Tailwind CSS · MySQL · Laravel AI SDK · MCP server · queued mail

```mermaid
flowchart LR
    Host["Host workspace<br/>Vue 3 + Inertia"]
    Guest["Guests<br/>event page, form, ticket, certificate"]
    Staff["Door staff<br/>phone check-in"]
    AI["AI clients<br/>Cursor, Claude, ChatGPT"]
    App["Laravel 13 application"]
    Tools["AI tool layer<br/>permission gate + approvals"]
    DB[("MySQL")]
    Queue["Queue worker<br/>mail-priority, ai, default"]
    Mail["Email delivery"]
    Files["Private file storage<br/>uploads, certificate PDFs"]
    Ext["Luma API · Google Forms"]

    Host --> App
    Guest --> App
    Staff --> App
    AI -- MCP --> Tools
    App --> Tools
    Tools --> App
    App --> DB
    App --> Files
    App --> Queue
    Queue --> Mail
    Ext -- import + sync --> App
```

- **Components on a canvas.** Each event is a set of components (event page, form, reviewer, tickets, check-in, certificates) connected by typed outputs, so an accepted list flows from review into tickets, emails, and certificates.
- **One AI tool layer.** The in-app assistant and the MCP connector call the same tools, which run the same actions as the builder under the signed-in user's permissions.
- **Background work.** Mail and AI jobs run on database queues with priority ordering, so entrance-card and code emails go out first.

---

## 2. Import Sign-ups and Run the Event

<img src="assets/01-landing-import-dashboard.png" alt="Tibeb Events landing page with a Luma import field and an event dashboard showing attendees, emails, check-in, and certificates" width="100%" />

**What it does.** The landing page invites organizers to import an event from Luma, Google Forms, or a CSV, and previews the event dashboard with attendees, team, emails, check-in, and certificates.

**How it's built & integrated**
- The **External form** component pulls registrations from the Luma API, a Google Form picked through Google sign-in, or an uploaded CSV/XLSX file.
- Imported rows are exposed as the same `form.submissions.v1` output as a native form, so reviewers, tickets, emails, and certificates work on them unchanged.
- Connected sources keep syncing on a schedule (Luma until shortly after the event ends, Google Forms for a fixed window), and re-uploaded files match rows by id or email.
- The public site is server-rendered by Laravel through Inertia, with the Vue 3 front end built by Vite.

---

## 3. AI Event Setup from One Sentence

<img src="assets/02-ai-event-setup.png" alt="Tibeb assistant turning the sentence about a two-day design meetup into draft event page, application form, reviewer rubric, tickets, check-in, and certificates" width="100%" />

**What it does.** A host describes the event in one sentence, and the assistant drafts the pieces it names (event page, application form, reviewer rubric, tickets, check-in, certificates) as drafts for the host to approve.

**How it's built & integrated**
- The assistant runs on the Laravel AI SDK; the sentence is matched to skills such as Form, Page, Mail, Review, Ticket, Certificate, and Check-in.
- Tools never touch the database directly: they call the same actions the builder uses, so owner/co-host rules, validators, and limits still apply.
- New pieces stay drafts until the host asks to publish, and anything the host did not name becomes a suggestion card instead of a built component.
- Every tool call is written to an activity log with its outcome, including refusals.

---

## 4. Registration Forms

<img src="assets/03-registration-form.png" alt="Mobile application form for Addis Design Meetup next to the form builder with question settings" width="100%" />

**What it does.** Hosts build application and registration forms field by field, with required rules, caps, closing dates, and file uploads; the assistant can draft the questions.

**How it's built & integrated**
- Forms are documents made of typed questions (short text, email, links, uploads, choices), edited in the builder and rendered on the public event link.
- Registration can close automatically when seats run out or a closing date passes.
- Public pages render through a shared renderer, so the builder preview and the live page paint the same document.
- Submissions feed the reviewer, which accepts or declines applicants or grades them with scores.

---

## 5. AI Assistant with Host Approval

<img src="assets/04-ai-assistant-approval.png" alt="Assistant conversation showing drafted emails as approval cards with Approve, Edit, and Cancel buttons" width="100%" />

**What it does.** The assistant reads applications, drafts emails, and edits pages, but nothing is sent, published, or changed until the host presses Approve.

**How it's built & integrated**
- Sensitive actions become approval cards that show exactly who is reached and what the message says, with Approve, Edit, and Cancel.
- Unapproved actions expire on their own, so a stale draft cannot be sent later by accident.
- Account settings control which sensitive tool groups the AI may use, and the server checks those permissions before a tool runs.
- The MCP connector lets outside AI tools such as Cursor, Claude, or ChatGPT use the same tools after the host signs in and approves access.

---

## 6. QR Tickets and Door Check-in

<img src="assets/05-qr-ticket-check-in.png" alt="Guest ticket with QR code on a phone next to the door check-in screen showing checked in, not yet, and revoked counts" width="100%" />

**What it does.** Every accepted guest gets a ticket with a QR code, and door staff scan it on any phone. The check-in screen shows checked-in, not-yet, and revoked counts and supports manual search.

**How it's built & integrated**
- A ticket gives each person on a connected list an unguessable code, a QR image, and a private ticket page with PDF download.
- Check-in is a phone-first page for invited staff; a camera button reads the QR code, and typed codes work if the camera is unavailable.
- Offline scans are kept on the phone and synced later; the first synced scan wins, and a second device learns about a duplicate when it syncs.
- Check-ins can be undone without deleting the record, and exported as CSV for the organizer.

---

## 7. Certificates with Verification

<img src="assets/06-certificates.png" alt="Certificate of participation with signatures and a verify QR code beside the certificate email with download and LinkedIn share buttons" width="100%" />

**What it does.** Hosts design a certificate once and issue it to every attendee. Each certificate carries a QR code that opens a verification page, and recipients can download it or share it on LinkedIn.

**How it's built & integrated**
- One shared design is drawn per person on a connected list, with ranks (1st, 2nd, 3rd, participant) changing only the title, accent color, and medal.
- Publishing renders one PDF per person and stores it outside the web root; each file gets a public id and a private link.
- The verify page shows a "Verified certificate" badge with the name, rank, event, issue date, and id, and links to the PDF and LinkedIn.
- Certificate files are regenerated through reissue jobs when a design changes.

---

## Note

The production source code for Tibeb Events is private. This repository is the public product and architecture showcase.

Built by [Natnael Eskinder](https://natnaelesk.com) · [GitHub](https://github.com/natnaelesk)
