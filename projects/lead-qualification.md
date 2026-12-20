# AI Lead Qualification

This workflow connects Gmail, Gemini, and Supabase to organize incoming leads and help identify which prospects need attention first.

## Workflow architecture

```mermaid
flowchart LR
    A[New lead email] --> B[Gmail intake]
    B --> C[Extract lead details]
    C --> D[Gemini qualification]
    D --> E[Score and priority]
    E --> F[Supabase lead record]
    F --> G[Review priority prospects]
```

## Workflow

1. Read an incoming lead from Gmail.
2. Extract relevant business and contact details.
3. Use Gemini to evaluate the lead against qualification criteria.
4. Assign a qualification score and priority.
5. Store the structured lead record in Supabase.

## Example output

A lead can be assigned a score and a priority label such as **HOT**, making it easier to review the strongest opportunities first.

## Technology

**Gmail · Gemini · Supabase · n8n**

[Back to the profile](../README.md)
