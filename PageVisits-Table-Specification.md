This document describes the structure and indexing strategy for the `PageVisits` table used to log user page visits in the Blazor application.

## Purpose

The `PageVisits` table is designed to capture detailed information about each page a user visits within the application. This data supports analytics, session tracking, and user behavior insights.

## Table Structure

| Column Name     | Data Type       | Description |
|-----------------|------------------|-------------|
| `Id`            | INT (PK)         | Auto-incrementing primary key |
| `UserId`        | NVARCHAR(100)    | Identifier for the user |
| `Url`           | NVARCHAR(2048)   | Full URL of the visited page |
| `PageName`      | NVARCHAR(255)    | Optional friendly name or route |
| `TimestampUtc`  | DATETIME         | UTC timestamp of the visit |
| `UserAgent`     | NVARCHAR(512)    | Browser or device information |
| `SessionId`     | NVARCHAR(100)    | Session identifier |
| `ReferrerUrl`   | NVARCHAR(2048)   | Previous page URL |
| `IpAddress`     | NVARCHAR(45)     | IP address of the user |

## Indexing Strategy

To optimize query performance, especially for analytics and filtering, the following indexes are recommended:

- `IX_PageVisits_UserId`: Speeds up queries filtering by user.
- `IX_PageVisits_TimestampUtc`: Improves performance for time-based queries.
- `IX_PageVisits_Url`: Helps with URL-based analytics and filtering.

## Usage Scenarios

- Tracking user navigation patterns
- Session analysis and diagnostics
- Page popularity and engagement metrics
- Security and audit trail support
