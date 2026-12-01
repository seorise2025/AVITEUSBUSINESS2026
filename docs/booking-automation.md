# Booking automation (Google Calendar, Google Meet, Zapier)

Status on 1 December 2026: **planned, not live.** The website side is built (see "Booking: Google Calendar and Google Meet" in the README). The Zapier workflows below are waiting on the owner actions listed at the end.

## How a booking flows

1. A visitor picks a free 20-minute slot on the website (Contact page, or the button after the lead form).
2. Google Calendar puts the call in the Aviteus diary and emails the visitor an invite with a Google Meet link.
3. Zapier sees the new event and runs the workflows below.

## Owner decisions (1 December 2026)

| Question | Answer |
|---|---|
| Alert channel | Email, sent through the Aviteus Gmail account |
| Alert recipient | Vikas Pandey directly (address to be supplied) |
| Lead log | Both a Google Sheet and Zoho CRM |
| Events that alert | New booking, cancellation, and 1 hour before the call |

## The three workflows

Zapier allows one trigger per workflow, so the setup is three small workflows. Each one acts only on events titled "Free 20-minute review" and ignores every other event in the diary.

| Workflow | Trigger (Google Calendar) | Steps |
|---|---|---|
| New review booking | New event on the Aviteus calendar | 1. Skip anything that is not a review booking. 2. Email Vikas: booker's name, email, phone, booking form answers, date and time, Google Meet link. 3. Add a row to the "Review bookings" Google Sheet. 4. Create or update the lead in Zoho CRM, matched on email so there are no duplicates, with lead source "Website booking". |
| Booking cancelled | Event cancelled | 1. Skip non-review events. 2. Email Vikas. 3. Mark the Sheet row "Cancelled" (found by event ID). 4. Tag the Zoho lead "Booking cancelled" for follow-up. |
| Call prep reminder | Event start, 60 minutes before | 1. Skip non-review events. 2. Email Vikas a short prep note: who is coming, their answers and the Meet link. |

### Google Sheet columns

Booked at · Call date and time · Name · Email · Phone · Business name · What they need help with · Google Meet link · Event ID · Status (Booked, Cancelled, Held, No-show) · Zoho lead link · Notes

## Rules

- Every workflow is tested with a real test booking before it goes live, then the test booking is cancelled.
- Workflows are private to the Zapier account they run in.
- Lead data lives only in Aviteus business accounts (calendar, Gmail, Drive, Zoho). Never in a personal account.
- No credentials are stored in this repository. Connections are made inside Zapier.

## Blocked on (owner actions)

- [ ] **Google appointment schedule created** in the Aviteus account, with Google Meet on (steps in the README). One test booking made, so the workflow can read a real booking event.
- [ ] **Aviteus Google account connected in Zapier** for Google Calendar, Gmail and Google Sheets. Google Sheets is currently linked to a personal account and must be switched to the business account.
- [ ] **Zoho CRM connected in Zapier.** Zoho CRM is a Premium app on Zapier, so check the Zapier plan supports it.
- [ ] **Vikas's work email** for the alerts.
- [ ] **Which Zapier account to use.** Prefer an Aviteus-owned Zapier account over a personal one, so the automations keep running if staff change.
