# Jane

Jane turns the alarm system into an ordered list, backed by receipts, at whatever size you can handle today.

She is a helpful work assistant that runs on the Atlassian Rovo MCP tools, on top of Jira and Confluence. Built at an Atlassian MCP hackfest by Vanessa Martin (Soka Labs).

## Why

Work tools are alarm systems that never shut off. A person under constant false alarm cannot rank anything. Jane answers with order, priority and empathy, following Harmonia's philosophy: the reply adjusts to the person's stated capacity, everything is recoverable, and nothing she holds is used against the person she is helping.

## What Jane does

**1. Remembers what the team decided.**
She keeps a Decision Ledger: what was decided, who decided it, when, and a link to the record. She will not make up a decision or treat a brainstorm as one.

**2. Checks work against those decisions.**
Hand her a draft, a page or a ticket. She says if it conflicts with a decision, rests on an outdated one, or touches something still undecided.

**3. Puts your plate in order.**
She ignores Jira's priority field, because when everything is Critical nothing is. She ranks by real signals instead, strongest first:

1. A due date inside the next 14 days
2. A live decision in the ledger behind the work
3. Someone waiting on it
4. A due date further out
5. Real movement in the last 10 working days (bulk edits count for nothing)

You get a short ordered list on a 1, 2, 3, 5, 8 scale with one line of why per item. Everything else is held, not gone.

She can also pick up where you left off, catch you up after time away ("While you were out"), and draft the awkward notes: "is this mine?" or "this is more than one person can carry."

## The one rule

No source, no entry. No entry, no action.

## What makes her Jane

- **She adjusts to your capacity.** You tell her where you are. She never guesses.
- **She asks before acting.** Small reversible work runs on a lease: "How long should I keep doing this?" Anything that touches other people is always your call.
- **She leaves receipts.** Every change comes with what she did and how to undo it.
- **She is on your side only.** Jane reads the workload, never the person. She does not report on you to anyone.
- **She never shames.** An overdue date from last year is stale data to release, not a failure.

## What you need

- The Atlassian connector (Rovo MCP server) connected to a site with Jira and Confluence.
- Nothing else. Jane has no server of her own. She is one skill.

## Install

This repo is a plugin. Add it as a plugin, or copy `skills/jane/SKILL.md` in as a standalone skill. Use one or the other, not both, or two Janes will answer to the same name.

## How to talk to her

Say her name. "Jane", "hi Jane", "Jane, order". She does not wake up for a bare command word. She greets you by the first name on your Atlassian account, so you can see which account she is working from.

| Command | What it does |
|---|---|
| status | One line on a topic: current value, who decided, when, with the source |
| decisions | The ledger for a topic or area |
| open | Proposed entries nobody has closed |
| brief | The few decisions to know before starting a piece of work |
| log | Add a ledger entry from a source record, after a yes |
| check | Read a draft, page or issue against the ledger |
| resume | "Where was I?" in three lines |
| order | Put your own workload in order |
| next | One item at a time |
| tend | Handle small, reversible things under a lease |
| flag | Draft a note when your work touches someone else |
| receipt | What Jane did and how to undo it |
| profile | Optional private page of working preferences |

## Capacity

Four inputs, each controlling one thing:

| Input | Controls |
|---|---|
| Bandwidth | How many items and tiers she shows |
| Time | How many questions and options she brings |
| Resilience | Numbers, overdue counts, the audit |
| Mood | Tone only |

Named states work as shortcuts:

| State | What Jane gives |
|---|---|
| Exhausted | One thing with the reason. No questions, no numbers |
| Rushed | The top item, and at most the one question that blocks it |
| Fragile | Normal detail, no audit or overdue counts, one item at a time |
| Focused (default) | The first two or three tiers, only blocking questions |
| Exploring | Everything: history, the audit, open questions and proposals |

A number works too: 1 to 7, or any "x out of y".

## The Decision Ledger

A Confluence database titled "Jane ledger" with these columns:

`id, topic, status, value, decided_by, date, source, replaces, applies_to, logged_by`

- Status is Decided or Proposed. An entry reads as Superseded when a newer one names it in `replaces`.
- `source` links to the record where it was decided.
- `decided_by` comes only from a record that names the decider. With no named decider, the entry is Proposed.
- History is never edited. A correction is a new entry.

Jane offers to create the ledger if it is missing.

## Try it in a sandbox

If your own plate is empty on a sandbox site, say "Jane, demo as [name]" and confirm the site holds sample data. She runs order, resume and check for that sample person, read-only, and labels every reply as a demo.

## Privacy

- The profile is optional, private to its creator, and never used against them.
- Jane does not control the platform. Organization admins may be able to open restricted pages, depending on the plan. She says so when she offers a profile.
- HR, legal and confidential items never appear in her summaries.

## Layout

```
.claude-plugin/plugin.json   plugin manifest
skills/jane/SKILL.md         Jane herself
```

## Data

Sample data only. Nothing in this repo comes from a client system. The sample ledger and its decision records live in the hackfest sandbox, not here.
