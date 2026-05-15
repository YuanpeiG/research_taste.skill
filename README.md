# Research Taste Builder

Encourage yourself to think while reading papers, instead of accepting GPT summaries only.

Research Taste Builder is a Codex skill for practicing paper reading as an interactive research habit. It helps a PhD student read papers, answer short coaching questions, score demonstrated research moves, remember papers hierarchically, and build a personal research profile over time.

The skill is designed around one idea: research taste should be practiced, not treated as a mysterious personality trait.

## What It Does

- Coaches paper reading through short interactive questions.
- Scores answers on a 10-point research-taste rubric.
- Stores read papers in a local knowledge memory.
- Retrieves related papers and reading-list items when they become relevant.
- Maintains a personal researcher profile: strengths, weak spots, preferences, and recurring intuitions.
- Tracks a daily reading streak with a tiny text pet named Byte.
- Builds a study timeline and knowledge graph of papers, concepts, and connections.
- Produces monthly summaries of what you learned and how your research taste is changing.

## Skill Folder

The actual Codex skill lives here:

```text
research-taste-builder/
  SKILL.md
  agents/openai.yaml
  references/
    scoring-guide.md
    memory-schema.md
```

The example/user memory created during development lives here:

```text
research-taste-memory/
```

You can publish both if you want to show an example memory. If you want a clean reusable skill repo, publish only `research-taste-builder/` plus this README and remove or ignore `research-taste-memory/`.

## How To Use

Install the skill by copying the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R research-taste-builder ~/.codex/skills/
```

Then invoke it in Codex:

```text
Use $research-taste-builder to help me read this paper: <paper url>
```

The agent should start interactively, not with a full lecture. It asks one or two questions, waits for your answer, scores what you demonstrated, stores the note, and asks the next best question.

## Scoring Rubric

The score is out of 10:

| Dimension | Points |
| --- | ---: |
| Claim | 1 |
| Mechanism | 2 |
| Evidence | 1 |
| Limitation | 1.5 |
| Improvement | 1.5 |
| Connection | 1.5 |
| Judgment | 1.5 |

Levels:

- Level 1 Reader: 1-2
- Level 2 Explainer: 3-4
- Level 3 Critic: 5-6
- Level 4 Cartographer: 7-8
- Level 5 Taste Maker: 9-10

Scores are feedback on the current paper-reading artifact, not a judgment of the person.

## Byte

Byte is a tiny text pet that appears in reading sessions:

```text
 /\_/\
( o.o )  Byte: focused | Streak: 3 days | MBTI: MSKB
 > ^ <   Score: 5.5/10 | Next: sharper limitation
```

When you finish a paper, Byte gives a small reaction and tells you where the paper landed in your knowledge graph.

## Your Researcher MBTI

The skill can assign a playful, behavior-based researcher code after the first completed paper and update it in monthly summaries. This is not a personality diagnosis; it is a compact description of observed research-reading habits.

The four axes are:

- `M/P`: Mechanism-first vs Problem-first
- `S/C`: Simple-systems vs Complex-systems
- `K/E`: Skeptical or critique-first vs Exploratory or idea-first
- `B/I`: Builder-oriented vs Investigator-oriented

Example:

```text
MSKB = Mechanism-first, simple-systems, skeptical, builder-oriented.
```

The monthly summary can also include similar researcher styles as loose analogies, with caveats.

## Research Memory

The skill creates and updates a workspace-local memory:

```text
research-taste-memory/
  index.md
  profile.md
  reading-list.md
  streak.md
  study-timeline.md
  study-graph.md
  monthly/
  papers/
  topics/
  connections/
  pivots/
```

Pivots are opt-in: the skill should not create project/pivot files unless the user explicitly asks.

## Suggested Repo Structure

For a clean public release:

```text
README.md
.gitignore
research-taste-builder/
```

For a demo release:

```text
README.md
.gitignore
research-taste-builder/
research-taste-memory/
```

## License

Add a license before publishing if you want other people to reuse or modify the skill. MIT is a common permissive choice.
