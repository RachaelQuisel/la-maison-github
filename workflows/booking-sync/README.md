# Booking sync to a shared calendar

## The process

A time-driven Google Apps Script reads reservation messages from the host’s Gmail account. Confirmations create calendar events, changes patch the existing event, and recognized cancellations remove the event associated with that reservation. The reservation identifier is stored in private event metadata and in a small Script Properties index.

```mermaid
flowchart LR
  Email[Booking email] --> Parse[Parse source, ID, guest, dates]
  Parse --> Valid{Recognized message?}
  Valid -->|No| Skip[Leave it for review]
  Valid -->|Yes| Match[Find reservation metadata]
  Match --> Create[Create new event]
  Match --> Update[Patch changed dates]
  Match --> Cancel[Remove canceled reservation]
```

## Inputs, decisions, and outputs

Inputs are message subject/body/date, source-specific reservation IDs, a target calendar, property timezone, default check-in/out hours, and the lookback window. A message must match a supported booking or cancellation format. Reservation requests and cancellation-policy notices are ignored.

The output is one calendar event per matched reservation, with source, guest name, stay interval, and private matching metadata. Unchanged bookings refresh the index without another calendar write. Updates deliberately preserve manual event descriptions. A missing local index can be recovered through the event’s reservation tag.

The public edition does not guess a three-night stay when the email lacks both a recognizable date block and a night count. It adds an explicit target-calendar setting rather than writing to the primary calendar by default.

## Setup

1. Create a private Apps Script project in the Google account that owns the booking inbox.
2. Add `Code.gs`, `Config.gs`, and `appsscript.json` from this folder.
3. Enable the advanced Calendar API v3 service. Review the requested Gmail and Calendar permissions.
4. Set `CALENDAR_ID` to a dedicated test calendar. Set timezone, location, check-in/out defaults, earliest relevant check-in, and lookback windows for your property.
5. Leave `ENABLED: false` while reviewing configuration and running the local tests.
6. Use representative messages from your own inbox to check the parsers and proposed dates in a test project. Email layouts can change.
7. Explicitly enable the test project and run `syncReservations` manually. Inspect created/updated/deleted events, guest names, timezones, and matching metadata. Run it again to check idempotency.
8. Only after that review, choose the intended calendar and run `setupTrigger` for the 15-minute schedule. `deleteTrigger` pauses that handler. `backfillReservations` deliberately uses the wider configured lookback.

## Failure handling and verification

An unrecognized message format needs parser review; do not infer that a missing event means no booking exists. A cancellation can remove an event. The bounded duplicate lookup can remove duplicate tagged events. Keep a calendar backup before enabling this on operational data.

The local harness checks confirmation parsing, cross-year dates, Vrbo request handling, cancellation false positives, disabled defaults, no duplicate on a repeated run, changed-date patching, preservation of manual notes, adoption of hand-added events, recreation after deletion, and cancellation cleanup. These mocked checks do not establish that a trigger or permission is configured in another account.

## Maintenance notes (November 2026)

- **Lost authorization stops the sync without an error you'll see.** A password change on the Google account that owns the project revokes Gmail grants. The time trigger then stops running and new bookings simply stop appearing. Open the project, run `syncReservations` once, and approve the permissions again. Then confirm the Triggers page shows a recent last run.
- **Vrbo request emails.** `Reservation from …` is also sent for messages on unaccepted or declined requests. Those bodies still show "Available when booked" in place of the traveler phone, so they are skipped. The owner's `Re: Reservation request from …` copy that says "confirmed your reservation" counts as a booking, because some request-to-book stays receive no other confirmation.
- **Hand-added booking events.** An event titled `Airbnb: Name` or `VRBO: Name` with `Reservation: {id}` in its description is adopted and tagged instead of duplicated. This lets you repair missed bookings by hand or by calendar import before turning the trigger back on.
- **Deleted events.** Calendar reports a hand-deleted event as 410 "Resource has been deleted". This is now handled like 404, so a later change recreates the event.

Cleaner assignment, Airtable reconciliation, and cleaner messaging are separate processes. This folder documents Gmail-to-Calendar synchronization.
