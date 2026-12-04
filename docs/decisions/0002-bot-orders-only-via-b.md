# 0002: Bot orders only via `/b` chat, menus or the V wheel

## Status
accepted

## Date
2026-11-17

## Context
Bots could be ordered from free chat text. Source: docs/ROADMAP.md "Owner decisions (2026-11-17)".

## Options considered
- Parse ordinary chat for orders: easy to trigger by accident.
- Only `/b <command>`, the clickable menus and the V wheel.

## Decision
We will take bot orders only via chat `/b <command>` (and the clickable menus or V wheel). Ordinary chat must never trigger bot orders.

## Consequences
Chat stays free text; `shared/bots/social.js` parses only `/b`. A bot's own socket may never send a slash command or a bot order (`botMayNotSend`).
