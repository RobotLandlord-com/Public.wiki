

## Overview
The `UserAuditLog` table provides a centralized audit trail for tracking user-related events across the system.
It records key actions such as account creation, updates, logins, and other significant changes, along with contextual metadata.

## Purpose
- Maintain a historical record of user activity and changes.
- Support debugging, analytics, and compliance auditing.
- Enable traceability for operations triggered by or affecting a user.

## Table Structure

| Column Name       | Type           | Description |
|-------------------|----------------|-------------|
| `UserAuditLogId`  | `int` (PK)     | Surrogate primary key for the audit log entry. |
| `UserAccountId`   | `int` (FK)     | Foreign key referencing the `UserAccount` table. |
| `EventType`       | `nvarchar(50)` | Type of event (e.g., `Created`, `Modified`, `Deleted`, `Login`). |
| `EventSource`     | `nvarchar(100)`| Optional source of the event (e.g., `UserContactInfo`, `UserPreferences`). |
| `EventTime`       | `datetime2`    | Timestamp of the event (defaults to UTC). |
| `Details`         | `nvarchar(MAX)`| Optional JSON or text describing what changed. |
