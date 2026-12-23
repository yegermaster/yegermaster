# Shared Calendar: plan together by just typing

**A shared visual calendar for two people. You add events by typing a normal sentence, and the app turns it into a calendar picture you can glance at or send.**

> Built for personal use, so the code stays private. This page describes the design.

| | |
|---|---|
| **Who it's for** | Couples and families who share one schedule, and don't want to learn a calendar app. |
| **The problem** | Calendar apps make you fill in forms: title, date, time, repeat. People just want to write "dinner Friday at 7" and be done. |
| **The design answer** | One text box. An AI model reads the sentence and returns only structured data (title, date, time, who, repeats). If something is missing or unclear, the app **asks a follow-up question instead of guessing**. |
| **What you see** | The calendar is drawn as a picture (week, month or year), coloured by person, so it reads at a glance and can be shared in a chat. |
| **Hebrew-friendly** | Right-to-left text, Hebrew calendar dates alongside the regular ones, and Israel's time zone handled correctly. |

**Design choices worth noting**
- The AI never writes free text back. It only fills a strict form, so it cannot invent events.
- No login: access is one private link, which keeps it simple for two people.
- It costs nothing to run, built entirely on free tiers.

**Stack:** Next.js · TypeScript · Supabase (Postgres) · Gemini API · server-side image rendering

[← Back to all projects](../README.md)
