# 🧩 UserPreference Table Plan

## Overview
The `UserPreference` table stores customizable settings for each user in a flexible, scalable way. It uses a **key-value pair model**, allowing each user to have zero or more preferences, with each preference uniquely identified by a combination of the user's ID and the preference key.

## Purpose
- Decouple personalization settings from core identity tables.
- Support extensible user customization (e.g., flair, theme, language).
- Enable easy querying and updating of individual preferences.

## Table Design

| Column Name       | Type           | Description |
|-------------------|----------------|-------------|
| `UserAccountId`   | `int` (FK)     | Foreign key to `UserAccount` |
| `PreferenceKey`   | `nvarchar(100)`| Name of the preference (e.g., `AddFlair`, `Theme`) |
| `PreferenceValue` | `nvarchar(500)`| Value of the preference (e.g., `"🌟"`, `"dark"`) |

## Constraints
- **Primary Key**: Composite key on `(UserAccountId, PreferenceKey)`
- **Relationship**: Each `UserAccountId` can have **0 or more** preferences.
- **Uniqueness**: Each `(UserAccountId, PreferenceKey)` pair must be unique.

## Example Use Cases

| UserAccountId | PreferenceKey | PreferenceValue |
|---------------|---------------|-----------------|
| `101`         | `AddFlair`    | `"🌟"`           |
| `101`         | `Theme`       | `"dark"`        |
| `102`         | `Language`    | `"en-US"`       |

## Benefits
- **Scalable**: Easily add new preference types without schema changes.
- **Flexible**: Supports both system-defined and user-defined settings.
- **Efficient**: Queries by `UserAccountId` are fast and straightforward.
