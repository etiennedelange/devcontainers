---
type: Decision Log
title: Decisions
description: Decisions made in this project, with date, status and reason
tags: [decisions]
generated: { by: "claude-code/2.1.358", at: "2026-12-30T07:27:43Z" }
---

# Decisions

One section per decision, numbered in order.

## D-001: Project docs are an Open Knowledge Format (OKF) v0.3 bundle in docs/

- Date: 2026-12-30
- Status: accepted
- Decided by: owner
- Decision: Project documentation lives in `docs/` as an OKF v0.3 bundle. [index.md](index.md) is the entry point. Every other page has `type`, `title` and `description` frontmatter and an entry in the index.
- Why: The owner wants a standard documentation format that agents can read.
- Affects: `docs/`
