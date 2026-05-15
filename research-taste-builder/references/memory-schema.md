# Research Taste Builder Memory Schema

Store research taste memory in the user's active workspace:

```text
research-taste-memory/
  index.md
  profile.md
  reading-list.md
  streak.md
  study-timeline.md
  study-graph.md
  monthly/
    YYYY-MM.md
  papers/
    <field-or-topic>/
      <year>-<first-author>-<short-title>.md
  topics/
    <topic>.md
  connections/
    <connection-cluster>.md
  pivots/
    <pivot-name>.md  # create only when the user explicitly asks to store a pivot
```

Use lowercase slugs with hyphens. Keep titles readable.

## Paper Note Template

```markdown
---
title: ""
authors: []
year:
venue:
url:
ids: []
fields: []
methods: []
tasks: []
concepts: []
status: in-progress
score: 0
level: "Level 0: Unstarted"
last_read: YYYY-MM-DD
---

# Title

## One-Sentence Claim

## Why It Matters

## Core Intuition

## Evidence

## Limitations

## Possible Improvements

## Related Papers In My Memory

## Cross-Field Connections

## Research Pivots

Only fill this section when the user explicitly asks to save or develop a pivot. Otherwise, keep project-like thoughts under Possible Improvements or Session Log.

## Taste Judgment

## Session Log

### YYYY-MM-DD
- Observed score:
- User answers:
- Next question:
```

## Topic Note Template

```markdown
# Topic Name

## Papers

## Repeated Patterns

## Open Questions

## Methods That Transfer

## Pivots
```

## Profile Template

```markdown
# Researcher Profile

## Current Archetype

Not enough papers yet. Classify after every 10 stored papers.

## Current Researcher MBTI

- code:
- updated:
- evidence:

## Papers Read Count

0

## Score History

## What The User Cares About

## Strengths

## Weak Spots

## Preferred Research Style

## Proposal-Building Needs

## Evidence Log
```

## Reading List Template

```markdown
# Reading List

## Read Now

## Important

## Maybe

## Skip For Now

## Read
```

## Streak Template

```markdown
# Reading Streak

## Current

- current_streak_days:
- longest_streak_days:
- last_active_date:

## Activity Log

### YYYY-MM-DD
- activity:
- papers:
- score_delta:
- note:
```

## Monthly Summary Template

```markdown
# Monthly Summary: YYYY-MM

## Papers Read

## Main Focus

## What I Learned

## Recurring Intuitions

## Improvement Ideas

## Strengths

## Weak Spots

## Reading List Changes

## Researcher Archetype

## Your Researcher MBTI

- code:
- meaning:
- evidence:

## Similar Researcher Styles

- name or archetype:
- why similar:
- caveat:

## Next Month Suggestions
```

## Study Timeline Template

```markdown
# Study Timeline

## YYYY-MM-DD

- Paper:
- Score change:
- Key insight:
- Connection:
- Reading-list update:
```

## Study Graph Template

````markdown
# Study Graph

## Current Map

```mermaid
graph TD
```

## Nodes

## Edges

## Open Threads
````

## Paper Completion Log Template

Use this in the paper note when a paper is finished:

```markdown
## Completion

- finished_date:
- final_score:
- final_level:
- graph_location:
- primary_cluster:
- neighboring_papers:
- key_edges:
- open_thread:
- byte_reaction:
```

Paper recommendation entries:

```markdown
### Paper Title
- status:
- agent recommendation:
- user priority:
- reason:
- source:
```

## Idea Check Template

Use this inside a paper note's Session Log when the user proposes a mechanism:

```markdown
### Idea check: <idea name>
- user idea:
- known pattern / variant / potentially novel angle:
- closest related work:
- more elegant formulation:
- suggested reading-list updates:
```

## Connection Note Template

```markdown
# Connection Cluster

## Claim

## Linked Papers

## Why This Connection Matters

## Evidence For The Connection

## Speculative Leap

## Possible Project
```

## Pivot Note Template

```markdown
# Pivot Name

## Starting Observation

## Hypothesis

## Why Now

## Minimal Experiment

## Related Papers

## Failure Condition

## Time Bet
```

## Retrieval Procedure

Before asking related-work, connection, or pivot questions:

1. Search `research-taste-memory/` for exact title words, authors, arXiv ids, and user tags.
2. Search broad tags: field, method, task, dataset, evaluation type, failure mode, and intuition.
3. Search `profile.md` for the user's recurring strengths, weaknesses, and preferences.
4. Search `reading-list.md` for papers already recommended, deferred, or read.
5. Read only the most relevant notes.
6. Return 2-4 candidates with one-line reasons.

Useful searches:

```bash
rg -n "self-refine|feedback|iterative|refinement" research-taste-memory
rg -n "fields:|methods:|concepts:|Research Pivots|Cross-Field|Taste Judgment" research-taste-memory
rg -n "Strengths|Weak Spots|Proposal-Building Needs|agent recommendation|user priority" research-taste-memory
```

## Update Rules

- Store the user's own wording when it captures taste.
- Keep rough ideas; mark them as speculative instead of deleting them.
- Update the score and level after each meaningful answer.
- Add backlinks between paper notes and connection notes.
- Do not overwrite previous session logs. Append a new dated entry.
- If a connection is weak, store it with "speculative" rather than rejecting it.
- Do not create pivot files unless the user explicitly asks to save, track, or develop a project idea.
- Update `profile.md` only when there is evidence from the user's answer, not from guesses.
- Update `reading-list.md` when a paper is clearly useful, clearly optional, or clearly not worth reading now.
- When a user proposes a mechanism, store a short idea check if related work or a cleaner formulation is found.
- Update `streak.md` after meaningful research-reading activity.
- Update `study-timeline.md` and `study-graph.md` after meaningful papers, ideas, or connections.
- Update or create monthly summaries when requested, at month end, or after about 10 papers in a month.
- When a paper is finished, add a completion section to the paper note and report its knowledge-graph location.
