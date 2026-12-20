# AI Appointment Booking

This workflow checks calendar availability and manages booking requests before a time is confirmed.

## Booking flow

```mermaid
flowchart TD
    A[Appointment request] --> B[Check calendar availability]
    B --> C{30-minute slot available?}
    C -- No --> D[Offer another available time]
    C -- Yes --> E[Awaiting confirmation]
    E --> F{Confirmation received?}
    F -- No --> G[Keep request pending]
    F -- Yes --> H[Confirm booking and update calendar]
```

## Booking steps

1. Receive an appointment request.
2. Check the calendar for an available time.
3. Use 30-minute appointment slots.
4. Set the request to awaiting confirmation.
5. Confirm the booking after the required checks are complete.

## Key considerations

- Check calendar availability before offering a time.
- The workflow is designed to prevent double bookings.
- The workflow timezone is Asia/Karachi.

## Technology

**n8n · Calendar integration · AI-assisted request handling**

[Back to the profile](../README.md)
