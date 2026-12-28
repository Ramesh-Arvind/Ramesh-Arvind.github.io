---
layout: post
title: "What four small graphics cards taught me about AI agents"
date: 2026-12-28 05:35:00 +0100
description: "Notes from the ARC Prize 2026, a contest with visual puzzles that people solve easily and computers find hard."
subtitle: "Notes from the ARC Prize 2026, a contest with visual puzzles that people solve easily and computers find hard."
reading_time: "5 min read"
tags: [AI Agents, Kaggle, ARC Prize]
---

In autumn 2026 I took part in the ARC Prize on Kaggle, in the track called ARC-AGI-2. My entry is listed in 39th place among 3,543 teams, with a public score of 65.14 out of 100. The leading team reached 88. This post describes what I learned, for readers who have never seen the contest.

## The puzzles

Every puzzle shows a few pairs of small coloured grids. Each pair has a "before" and an "after". The task is to find the rule behind the pairs and apply it to a new grid. A rule may be as simple as filling every closed shape with red.

The programs run on a computer without internet. It has four graphics cards of modest size and twelve hours for 240 hidden puzzles. This limit makes the contest interesting, because a huge model does not fit and time is short.

## Writing a program and testing it

My entry does not guess the final picture. A language model writes a small computer program that should turn every "before" into its "after". The program is then run on all the examples. If one example comes out wrong, the model sees the difference and tries again.

This is a simple form of an AI agent. It acts, looks at the result and corrects itself. The examples work as a built-in test, and this makes the agent far more reliable than a model that only talks about its answer. The test is still not perfect. About one in four programs that passed all examples gave a wrong answer on the new grid.

I built on work that others had shared. The basic agent came from the team Tufa Labs, the language model from the Qwen team, and important parts for fitting it into memory from other participants. My own part was mostly in making the agent waste less.

## Where the time went

I expected that better thinking by the model would decide the result. A look at more than two thousand recorded attempts showed something more ordinary.

- In about a quarter of the attempts the agent thought until its budget was gone and never handed in a program. Asking for the best program shortly before the end helped.
- Long answers were cut off, and the reasoning in them was thrown away. Keeping that reasoning saved work.
- After every small step, the computer read the whole conversation again. Remembering the earlier part made everything faster.

Together with a stronger model, changes of this kind took the entry from 34 to 65 points.

## Better at home, worse in the contest

My last two entries were faster or more accurate in my own tests. Both scored slightly lower in the contest. I had chosen every change with the same 120 practice puzzles. After many rounds, some of my choices probably fitted those puzzles and little else.

Students know this effect. Somebody who practises with the same old exam many times gets very good at that exam. I should have locked away a set of puzzles at the start and looked at them only once. I do this now in every project.

## What I took back to my research

An agent is more than its language model. The memory, the time budget, the tests and the rule for stopping matter as well. When an agent fails, it pays to read what happened in the record before changing the model.
