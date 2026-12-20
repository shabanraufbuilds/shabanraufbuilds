# ORBIT AI — Client Growth Manager

ORBIT AI is an n8n-powered workflow that connects business inquiries, AI processing, calendar availability checks, and record management.

## Workflow architecture

```mermaid
flowchart LR
    A[Business inquiry] --> B[n8n intake]
    B --> C[Gemini: structure the request]
    C --> D[Gmail draft for review]
    C --> E[Calendar availability check]
    B --> F[Correlation ID]
    D --> G[Supabase activity log]
    E --> G
    C -. failure .-> H[Deterministic fallback]
    H --> G
```

## Workflow

1. Receive a business inquiry.
2. Use Gemini to turn unstructured information into structured data.
3. Prepare a Gmail draft for a person to review.
4. Check calendar availability.
5. Record workflow activity in Supabase.

## Reliability and control

- Gmail messages are drafted for human review rather than automatically sent.
- Correlation IDs help trace a request across workflow steps.
- A deterministic fallback path handles AI-processing failures.
- Workflow activity is recorded for later inspection.

## Technology

**n8n · Gemini 3.1 Flash Lite · Gmail · Google Calendar · Supabase**

[Back to the profile](../README.md)
