# Events

## Overview

The Events feature is used to create, configure, manage, and monitor events in the application.

An event connects the administrative setup with the candidate-facing registration and session flow.

## Purpose

The Events feature allows administrators to:

- Create and edit events
- Configure event dates and registration timing
- Associate an event with a Partner and Department
- Monitor event readiness
- Generate a Registration QR and registration link
- Manage registered candidates
- Configure candidate content
- Attach forms and assessments
- Configure admission
- Manage event partners
- Configure payments and promotions
- Send event messages
- Track candidate progress
- Create follow-up events
- Export event data

## Event Flow

```mermaid
flowchart TD
    A[Partner] --> B[Create Event]
    B --> C[Configure Event]
    C --> D[Check Event Readiness]
    D --> E[Generate Registration QR / Link]

    E --> F[Candidate Scans QR / Opens Link]
    F --> G[Candidate Registration]
    G --> H[Candidate Appears in Event Roster]
    H --> I[Candidate Joins Session]

    I --> J[Content]
    I --> K[Forms / Assessments]
    I --> L[Activities]

    J --> M[Candidate Progress]
    K --> M
    L --> M

    M --> N[Results / Follow-up]