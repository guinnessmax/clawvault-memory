# ClawVault Memory System

> Persistent memory architecture for AI agents that wake up with no context -- giving them structured recall across sessions.

## Problem

AI agents reset every session. They forget decisions, repeat mistakes, and lose context. Without persistent memory, every conversation starts from zero -- making long-term projects impossible.

## Solution

A vault-based memory system that gives AI agents:
- **Boot context:** compact summary loaded at session start
- **Structured recall:** decisions, lessons, project state in searchable vault
- **Session continuity:** checkpoint/sleep/wake lifecycle
- **Knowledge graph:** wiki-linked notes (Obsidian-compatible)
- **Cross-agent handoff:** one agent picks up where another left off

## Architecture

```
Session Start --> clawvault wake --> Load checkpoint
                                         |
                                    Read MEMORY.md
                                    (boot context)
                                         |
During Work --> clawvault checkpoint --> Save state
            --> clawvault search     --> Query vault
            --> clawvault remember   --> Store decision/lesson
                                         |
Session End --> clawvault sleep --> Summary + next steps
```

## Memory Types

- **Decisions:** what was decided, why, by whom (vault/decisions/)
- **Lessons:** mistakes with Problem/Cause/Solution/Prevention (vault/lessons/)
- **Projects:** active work with status and blockers (vault/projects/)
- **Handoffs:** session context for agent-to-agent transfer (vault/handoffs/)

## Key Design Principles

- **Files over database:** plain markdown = portable, versionable, human-readable
- **Wiki-links mandatory:** every note has 3+ links, zero orphans
- **Verification required:** every file operation must show raw output as proof
- **Boot context is tiny:** MEMORY.md stays under 2 pages, vault holds the rest
- **Compression matters:** achieved 59x compression of session context into vault notes

## Results

- **59x context compression** (full session -> structured vault notes)
- **Zero repeated mistakes** after lesson system implemented
- **Seamless handoffs** between Claude Opus and Gemini Flash agents
- **100% audit trail** of decisions with reasoning preserved

## Tech Stack

- **Vault format:** Obsidian-compatible markdown with YAML front-matter
- **Sync:** Syncthing (encrypted, cross-device)
- **Search:** keyword + semantic (clawvault search/vsearch)
- **Framework:** OpenClaw 2026.3.1
- **Agents:** Gemini 3 Flash (executor), Claude Opus 4.6 (strategist)

## What I Learned

- AI agents without persistent memory are toys, not tools
- Structured formats (YAML + markdown) beat free-form for recall
- Wiki-links create emergent knowledge -- agents discover connections
- The sleep/wake lifecycle is essential for multi-session projects

## Author

**Lukasz Kendzia** -- AI Systems Architect. Building memory systems that make AI agents actually useful over time.

*Part of my AI portfolio: [github.com/guinnessmax](https://github.com/guinnessmax)*
