# AI Appointment Booking

An appointment-booking workflow designed to check real calendar availability and manage booking requests before confirming a slot.

## Booking flow

1. Receive an appointment request.
2. Check calendar availability.
3. Work with 30-minute appointment slots.
4. Hold the request in an awaiting-confirmation state.
5. Confirm only after the required checks are complete.

## Key considerations

- Calendar availability is checked before a slot is offered.
- The workflow is designed to avoid double bookings.
- The configured timezone for the workflow is Asia/Karachi.

## Technology

**n8n · Calendar integration · AI-assisted request handling**

[Back to the profile](../README.md)
