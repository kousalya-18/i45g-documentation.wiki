# Dashboard

## Overview

The Dashboard is the main area available to an authenticated user.  
It provides access to the major functional areas of the application.

## Purpose

The Dashboard provides a central entry point for accessing:

- Events
- Forms / Assessments
- Candidate Activity
- Results / Progress
- Follow-up / Operations

## Dashboard Access

A user can access the Dashboard after successful authentication.

### Access Flow

1. User opens the application.
2. User provides the required login credentials.
3. System validates the credentials.
4. If authentication is successful, the user is redirected to the Dashboard.
5. The Dashboard displays the functional areas available to the user.
6. The user selects the required functional area.

## Dashboard Flow

```mermaid
flowchart TD
    A[Application Entry] --> B[Authentication]
    B --> C{Authentication Successful?}

    C -->|No| B
    C -->|Yes| D[Dashboard]

    D --> E[Events]
    D --> F[Forms / Assessments]
    D --> G[Candidate Activity]

    E --> H[Results / Progress]
    F --> H
    G --> H

    H --> I[Follow-up / Operations]