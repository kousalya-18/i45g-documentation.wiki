# Application Flow

## Overview

This page describes the overall flow of the application, from application entry through the main functional areas.

## High-Level Flow

```mermaid
flowchart TD
    A[Application Entry] --> B[Authentication / Registration]
    B --> C[Dashboard]
    C --> D[Events]
    D --> E[Forms / Assessments]
    E --> F[Candidate Activity]
    F --> G[Results / Progress]
    G --> H[Follow-up / Operations]
```

## Event Flow

```mermaid
flowchart TD
    A[Event Created] --> B[Event Configured]
    B --> C[Candidate Access]
    C --> D[Candidate Registration]
    D --> E[Forms / Assessments]
    E --> F[Candidate Activity]
    F --> G[Results]
    G --> H[Follow-up]
```

## Feature Relationship

```mermaid
flowchart TD
    A[Dashboard] --> B[Events]
    B --> C[Forms]
    C --> D[Assessments]
    D --> E[Arena & Canvas]
    E --> F[Results / Progress]
```

## Purpose of This Flow

The Application Flow provides a high-level view of how the different functional areas of the application are connected.

Detailed behaviour for each area is documented in its respective feature page.