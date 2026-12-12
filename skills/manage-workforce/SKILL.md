---
name: manage-workforce
description: Look up and manage a healthcare workforce in Planbase. Use when the user asks about their Planbase staff, shifts, schedule coverage, time off, credentials, clock-ins or timesheets, or wants to change them.
---

# Manage your workforce in Planbase

Use the Planbase tools for every fact about the user's organisation. Never guess names, ids, dates or hours.

## Look something up

1. Call `get_planbase_schema` to see which data this user can read and write.
2. Call `get_planbase_data` with every request you need in one call. Always pass a start and end for data with dates.
3. Answer with the result. If nothing matches, say so.

## Check coverage

Call `evaluate_planbase_schedule` before you suggest a schedule change. Pass `changes` to test an idea without saving it. Report the worst gaps first.

## Change something

1. Look up the ids with `get_planbase_data`.
2. Call `propose_planbase_changes`. The user confirms the change in a card, so do not say it is saved until they confirm it.

## Publish shifts and message people

`publish_planbase_shifts` and `message_planbase_user` act right away. Make sure the user has asked for the exact shifts, people and channels first. If anything is missing, ask.

## Clock in and out

`planbase_clock_in` and `planbase_clock_out` only work for the signed-in user, and only at the current time.

## Answer product questions

For "how do I" questions, call `search_planbase_help_articles`, then `read_planbase_help_article`, and link to the article.
