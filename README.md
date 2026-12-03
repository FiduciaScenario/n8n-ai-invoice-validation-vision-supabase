# AI Invoice & Receipt Validation Engine (n8n + Gemini Vision + Supabase)

A production-ready multimodal financial automation pipeline that processes both digital PDFs and mobile receipt photos—enforcing deterministic JavaScript math validation, hash-based duplicate blocking, and automated exception alerts.

## Live Demo (86s Walkthrough)



https://github.com/user-attachments/assets/3a54386b-0b37-4cb1-a3e1-2512281e79e3











## Architecture

```text
[Upload PDF / Photo] -> [IF: File Type Routing]
                          ├── (Digital PDF) --> [Extract Text] --┐
                          └── (Photo/Scan)  --> [Gemini Vision] -┴-> [JS Math & Hash Engine] -> [Supabase Insert]
                                                                                                  ├── (Unique Conflict) -> [Duplicate Blocked]
                                                                                                  └── (Discrepancy)     -> [Gmail Alert Draft]
```

## Key Engineering Features
* **Smart Multimodal Routing:** Keeps token costs low by sending digital PDFs through native text extraction while routing scans/photos to Gemini Vision with a strict JSON schema.
* **Zero-Hallucination Accounting Math:** JavaScript—not AI—validates `Net + VAT = Gross`, normalizes date formats, and computes a deterministic `invoice_hash`.
* **Idempotency & Duplicate Blocking:** PostgreSQL `UNIQUE` constraints paired with n8n error-branch routing catch re-uploads cleanly without crashing the pipeline.
* **Automated Exception Escalation:** Clean invoices log as `approved`; mismatched totals (e.g., vendor overcharges) flag as `needs_review` and draft a ready-to-send Gmail alert.

## Tech Stack
`n8n` • `Gemini Vision` • `JavaScript (ES6)` • `Supabase (PostgreSQL)` • `Gmail API`
