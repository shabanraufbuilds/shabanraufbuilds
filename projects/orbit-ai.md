# ORBIT AI — Client Growth Manager

ORBIT AI is an n8n workflow for handling business inquiries. It connects Gemini processing, calendar availability checks, Gmail drafts, and Supabase records.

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

## How it works

1. Receive a business inquiry.
2. Use Gemini to turn the unstructured information into structured data.
3. Create a Gmail draft for a person to review.
4. Check calendar availability.
5. Save workflow activity in Supabase.

## Reliability and control

- Gmail messages are saved as drafts for human review. The workflow does not send them automatically.
- Correlation IDs make it easier to trace a request through the workflow.
- A deterministic fallback path handles AI-processing failures.
- Workflow activity is saved for later review.

## Technology

**n8n · Gemini 3.1 Flash Lite · Gmail · Google Calendar · Supabase**

[Back to the profile](../README.md)
