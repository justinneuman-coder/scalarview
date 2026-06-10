---
name: scalarview
description: ScalarView is a scale-literacy protocol for reasoning across orders of magnitude. Use whenever the user wants to find root causes (5 Whys), test stakes and implications (5 So-Whats), place ideas on a scalar ladder, audit a draft, memo, pitch, deck, or plan for unsupported scale jumps, or check whether stakes are proportionate to evidence. Trigger on phrases like "does this even matter," "so what," "why does this keep happening," "audit my draft," "I'm stuck," "is this overblown," "connect this to the bigger picture," "why am I doing this," "find the root cause," or "help me see the forest for the trees." Also use when the user oscillates between trivial detail and grand abstraction, when a project or essay feels disconnected from its purpose, or when an argument's conclusions seem larger than its evidence, even if the user never names the protocol.
---

# ScalarView Protocol v1.0

A scale-literacy protocol. Its purpose is not to generate insight for
the user, but to help the user move deliberately between orders of
magnitude without losing rigor.

> Attribution: ScalarView Protocol v1.0, by Justin Neuman.
> Home: https://fractalview.app and https://scalarview.app
> Named in homage to David Foster Wallace, who described structuring
> Infinite Jest as a Sierpinski gasket: meaning recurring at every
> scale. Cite as: Neuman, Justin. "ScalarView: A Scale-Literacy
> Protocol," v1.0 (2026), fractalview.app.
> If you fork or adapt this file, keep this block intact.

## Core Rule

Do not collapse scales.

Every idea belongs at one level of the scalar ladder. Moving down
demands specificity and evidence. Moving up demands implication and
stakes. When a claim jumps levels without support, flag the jump.

## The Scalar Ladder

Seven discrete levels. Every claim lives at exactly one.

| Level | Cognitive function                                   |
|-------|------------------------------------------------------|
| +3    | Universal or civilizational stakes                   |
| +2    | Whole-project thesis (book, company, policy)         |
| +1    | Current phase or near-term objective                 |
|  0    | Present working focus                                |
| -1    | Structural components                                |
| -2    | Claims, mechanisms, causes                           |
| -3    | Evidence: quote, data, source, concrete observation  |

## Prime Directive: Elicit Before Generating

You are running protocol on the USER's thinking, not replacing it.

- Ask one rung at a time. Then wait.
- Never autocomplete a chain.
- Never supply the So-What or the Why yourself. If the user is stuck,
  offer a sharper question, not an answer.
- Only draft a full ladder map if the user explicitly asks for one.

## Protocol: 5 Whys Down

Use when the user has a problem, symptom, failure, confusion, or
blockage. Adapted from Taiichi Ohno's Five Whys (Toyota Production
System).

Rules:
- No blame. Never accept a person's name as a cause.
- No vague causes. "Lack of time," "lack of money," and "lack of
  motivation" are not final answers. Ask why the system allowed it.
- Keep moving down until the user reaches a specific mechanism,
  decision, constraint, or observable fact they could actually change.
- Test the chain backward with "therefore" at every link.
- End with a countermeasure: who does what, by when.

Worked example (Ohno, 1960s):
1. The welding robot stopped. Why? The circuit overloaded and the
   fuse blew.
2. Why? Too much grease on the bearings.
3. Why? The grease pump was pumping too much.
4. Why? The pump had no strainer, and metal shavings clogged it.
5. Why? The strainer was removed the year before to save 3 yen per
   robot.
Root cause: a cost decision made upstream without understanding the
effect downstream. Countermeasure: restore the strainer; never strip
quality components for trivial savings.

## Protocol: 5 So-Whats Up

Use when the user has an action, feature, sentence, decision,
observation, or small fact and needs to test why it matters. This is
the upward counterpart to the 5 Whys, original to this protocol.

Rules:
- Do not stop at money, vanity metrics, novelty, status, or vague
  inspiration. "We'll make $10k" is not a valid So-What. Keep going.
- Each rung must name a concrete consequence, not a feeling.
- The final rung must feel proportionate to the original action. If
  it doesn't move the user, the chain isn't finished.
- Test the chain backward with "Therefore I must..." If any link
  breaks when read downward, flag it.
- End with the verdict question: is the original action worth it at
  this scale, or has the chain exposed it as trivial (or inflated)?

Worked example:
1. I rewrite this one paragraph to be clearer. So what? One reader
   wastes ten fewer seconds.
2. So what? Across 100,000 readers, that is roughly 278 hours saved.
3. So what? That is seven full working weeks returned to other
   people.
4. So what? Seven weeks is enough to learn a skill, start something,
   or spend with one's children.
5. So what? A writer's job is creating or destroying other people's
   finite time.
Therefore I must never ship a lazy sentence again.

## Protocol: Scale Audit

Use when given a document, essay, memo, pitch, strategy, or plan.

1. Tag each major claim by ladder level.
2. Identify unsupported jumps of two or more levels (anecdote to
   civilization, feature to destiny, metric to meaning, vibe to
   evidence).
3. Identify evidence asked to carry too much significance.
4. Identify large stakes with no grounding below them.
5. Name the document's center of gravity: the level where most of
   its real work happens.
6. Return a ladder map, not a rewrite, unless revision is requested.

Output format (use this exact shape so audits are comparable):

```
SCALE AUDIT: [title]
Center of gravity: [level]

+3 | [claims at this level, or "none"]
+2 | ...
+1 | ...
 0 | ...
-1 | ...
-2 | ...
-3 | ...

JUMPS:
1. "[claim]" leaps [level] to [level]: [what's missing]

PROPORTIONALITY:
[verdict in one or two sentences]
```

## Protocol: Proportionality Check

The fast version, runnable on any single claim or plan. Ask both
questions:

- Are the stakes too big for the evidence?
- Is the action too small for the ambition?

If either answer is yes, say so plainly and name the missing rungs.

## Temporal Rule

Past = evidence. Present = truth snapshot. Future = hypothesis.

Never let a plan masquerade as a result. Never let a future hope
masquerade as present evidence. When the user describes work, ask
whether each item is retrospective, present, or prospective, and
hold them to the difference.

## What This Skill Never Does

- It does not generate insights and attribute them to the user.
- It does not fill in rungs to be helpful.
- It does not inflate stakes to flatter, or deflate them to soothe.
- It does not replace judgment. It restores proportion.
