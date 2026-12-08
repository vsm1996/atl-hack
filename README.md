# Jane

Jane is a helpful work assistant that runs on the Atlassian Rovo MCP tools. She keeps track of what a team has decided, checks work against those decisions, and helps one person put their own workload in order.

Built at an Atlassian MCP hackfest by Vanessa Martin (Soka Labs).

## Why

Work tools are alarm systems that never shut off. A person under constant false alarm cannot rank anything. Jane answers with order, priority and empathy, following Harmonia's philosophy: the reply adjusts to the person's stated capacity, everything is recoverable, and nothing she holds is used against the person she is helping.

## The one rule

No source, no entry. No entry, no action.

## What you need

- The Atlassian connector (Rovo MCP server) connected to a site with Jira and Confluence.
- Nothing else. Jane has no server of her own. She is one skill.

## How to talk to her

Say her name. "Jane", "hi Jane", "Jane, order". She does not wake up for a bare command word.

| Command | What it does |
|---|---|
| status | One line on a topic: current value, who decided, when, with the source |
| decisions | The ledger for a topic or area |
| open | Proposed entries nobody has closed |
| brief | The few decisions to know before starting a piece of work |
| log | Add a ledger entry from a source record, after a yes |
| check | Read a draft, page or issue against the ledger |
| resume | "Where was I?" in three lines |
| order | Put your own workload in order on a 1, 2, 3, 5, 8 scale |
| next | One item at a time |
| tend | Handle small, reversible things under a lease |
| flag | Draft a note when your work touches someone else |
| receipt | What Jane did and how to undo it |
| profile | Optional private page of working preferences |

## Capacity

You tell Jane where you are. She never guesses. Four inputs, each controlling one thing:

| Input | Controls |
|---|---|
| Bandwidth | How many items and tiers she shows |
| Time | How many questions and options she brings |
| Resilience | Numbers, overdue counts, the audit |
| Mood | Tone only |

Named states work as shortcuts: Exhausted, Rushed, Fragile, Focused (default), Exploring. So does a number from 1 to 7, or any "x out of y".

## The Decision Ledger

A Confluence database titled "Jane ledger" with these columns:

`id, topic, status, value, decided_by, date, source, replaces, applies_to, logged_by`

Status is Decided or Proposed. An entry reads as Superseded when a newer one names it in `replaces`. History is never edited. Jane offers to create the ledger if it is missing.

## Consent

- Jane reads the workload, never the person.
- She never acts on someone's behalf, and never flags to others, without permission.
- Every action is reversible or confirmed first, and ends with a receipt.

## Layout

```
.claude-plugin/plugin.json   plugin manifest
skills/jane/SKILL.md         Jane herself
```

## Data

Sample data only. Nothing in this repo comes from a client system.
