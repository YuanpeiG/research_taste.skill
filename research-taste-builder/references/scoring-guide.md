# Research Taste Builder Scoring Guide

Use this guide when the score feels ambiguous or the user wants detailed feedback.

## Scoring Anchors

### Claim, 1 point

- 0: Lists topic words or copies the abstract.
- 0.5: Captures the broad goal but misses the actual contribution.
- 1: States the core claim, method, or finding in the user's own words.

### Mechanism, 2 points

- 0: Restates the method.
- 1: Describes the pipeline or components.
- 2: Explains the feedback signal, representation, assumption, or causal story that makes the method work.

### Evidence, 1 point

- 0: Mentions results without interpretation.
- 0.5: Identifies a relevant result, experiment, proof, or example.
- 1: Explains how the evidence supports or weakens the central claim.

### Limitation, 1.5 points

- 0: Gives a vague limitation such as "needs more data."
- 0.5: Names a real weakness.
- 1: Explains why the weakness matters.
- 1.5: Identifies the hidden bottleneck or assumption behind the weakness.

### Improvement, 1.5 points

- 0: Suggests a generic extension.
- 0.5: Suggests a plausible change.
- 1: Connects the change to a specific limitation.
- 1.5: Makes the change simple, computable, or lower-complexity.

### Connection, 1.5 points

- 0: No connection.
- 0.5: Names adjacent work, another field, or a related paper.
- 1: Explains a meaningful comparison.
- 1.5: Places the paper in the user's knowledge graph or gives a cleaner problem representation.

### Judgment, 1.5 points

- 0: No judgment.
- 0.5: Personal like/dislike or vague value judgment.
- 1: Names a reason to pursue, avoid, read, skip, or test the direction.
- 1.5: Makes a calibrated bet with uncertainty, failure condition, or what would change belief.

## Feedback Rules

- Do not give maximum credit for eloquent but unsupported answers.
- Reward specificity more than confidence.
- Reward uncertainty when it is well calibrated.
- Penalize fake related work connections that only share keywords.
- Treat "I do not know yet" as useful evidence, then ask a smaller question.

## Session Ending

End with one of these exercises:

- Re-read one figure and explain whether it supports the main claim.
- Find one missing baseline or comparison.
- Write one project idea with hypothesis, method, and failure condition.
- Name one neighboring field and one idea that could transfer from it.
- Decide whether to spend another hour, day, week, or month on this direction.
