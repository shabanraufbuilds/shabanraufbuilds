# AI Lead Qualification

This workflow uses Gmail, Gemini, and Supabase to organise incoming leads and help decide which prospects need attention first.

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

## How it works

1. Read a new lead email in Gmail.
2. Extract the relevant business and contact details.
3. Use Gemini to assess the lead against the qualification criteria.
4. Give the lead a score and priority.
5. Save the structured lead record in Supabase.

## Example output

A lead can receive a score and a label such as **HOT**. This makes the higher-priority prospects easier to find and review.

## Technology

**Gmail · Gemini · Supabase · n8n**

[Back to the profile](../README.md)
