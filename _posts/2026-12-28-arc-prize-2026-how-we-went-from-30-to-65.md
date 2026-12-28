---
layout: post
title: "ARC Prize 2026: the way from 30 to 65 points"
date: 2026-12-28 05:38:00 +0100
description: "A write-up of my entry with the method, the steps that worked and the two that did not."
subtitle: "A write-up of my entry with the method, the steps that worked and the two that did not."
reading_time: "8 min read"
tags: [AI Agents, Kaggle, ARC Prize, Write-up]
---

This is the technical companion to my [short post about the ARC Prize](/blog/2026/what-four-small-gpus-taught-me-about-agents/). It describes how the entry worked and how it got there. Special terms are explained when they first appear.

## The task and the limits

ARC-AGI-2 consists of puzzles with small coloured grids. A few example pairs show a hidden rule, and the program has to apply the rule to a new grid. The answer must match in every cell, and two tries are allowed.

On Kaggle the program gets four L4 graphics cards with 24 GB each, no internet and twelve hours for 240 hidden puzzles. The public score is the percentage of correct answers on half of them.

## Progress over time

| Date | Main change | Public score |
|---|---|---:|
| August | A public notebook with a small model trained for these puzzles | about 30 |
| 10 October | A larger general model writes programs that are tested on the examples | 34.44 |
| 28 October | Newer model with a tool-using agent, first version | 24.58 |
| 29 October | Memory savings, sessions, review of the answer | 48.61 |
| 30 October | Reasoning of cut-off replies is kept | 51.39 |
| 31 October | A last call for a program, instructions placed inside messages | **65.14** |
| 1 November | More conversations at once, new order of retries | 64.31 |
| 2 November | Smaller model for more speed | 62.64 |

Each row contains several changes, so the table shows the progress and does not measure the effect of each change. The entry is listed in 39th place among 3,543 teams.

## Step 1: programs in place of pictures

The first entries produced the answer grid directly. They stayed close to 30 points, and training the small model further on my own synthetic puzzles did not lead to a better score in the contest.

The next version asked a general language model, Qwen3.8-27B, to write a Python program for each puzzle. The small model still ran next to it. A program can be tested. If it turns every example input into the right output, I call it verified. In my tests about three of four verified programs also gave the right answer for the new grid.

## Step 2: a model that hardly fits

The larger jump came with Qwen3.8-Flash-Next. This model is a mixture of experts. It contains 512 small networks per layer and uses ten of them for each token, which is a piece of a word. The complete model is too big for the four cards. Three measures made it fit.

- The experts are stored with 4 bits per number, in a version prepared by Intel.
- Only the 416 most used experts per layer are kept.
- A large table of word embeddings stays in the main memory of the computer.

The first version was slow, and about a fifth of the puzzles never got a first attempt. It scored below the old entry. I kept it because the weakness was speed, and speed could be repaired.

## Step 3: an agent with a workbench

The agent is based on the public "Duck" harness by Tufa Labs. The model can run Python code to explore a puzzle. With a second tool it submits a program and sees which cells are wrong. Then it tries again, up to a budget of 60,000 tokens.

I went through 2,184 recorded attempts and looked for waste. Five changes came out of this.

1. **A last call.** In 27 percent of the attempts the model never handed in a program. Shortly before the budget ends, the agent now asks for the best complete program.
2. **Keeping cut-off reasoning.** Long replies were cut, and their content was lost. Now it stays in the conversation.
3. **Sessions.** After every tool call the server had read the whole conversation again. Now it reads only the new part. In one pair of tests this raised the speed from 337 to 450 tokens per second.
4. **Fixed beginnings.** Changing the instructions at the start of a conversation forced a complete new reading. Such changes are now written into later messages.
5. **A second look.** The model sees the output of its verified program and may correct it. In two local tests this raised the number of correct answers from 77 to 80 and from 82 to 89.

At the end the verified programs vote. Every puzzle gets one attempt before any puzzle gets a second one.

## Step 4: memory decides the speed

With many conversations running at once, the cards read almost all experts at every step anyway. One more conversation therefore costs little time and adds one more token per step. The number of conversations is limited by the memory for their stored context, called the KV cache.

For this reason, freeing memory helped more than making a single conversation faster. A change that stores this context once in place of twice allowed 48 conversations where 32 had fitted. The speed rose from 427 to 554 tokens per second. A helper model that guesses the next tokens did the opposite. It made each conversation faster, took memory away, and the total speed fell.

![Share of correct answers against generated tokens per puzzle in local tests. The curve rises quickly for the first two attempts and flattens afterwards.]({{ '/assets/img/arc-score-vs-tokens.png' | relative_url }})

The figure shows why speed matters up to a point. In local tests one attempt per puzzle solved 64 percent of the outputs, two solved 74 percent and four solved 79 percent. In the contest there was time for about two.

## What did not carry over

My last two entries were better at home and slightly worse in the contest. Three explanations are possible, and I cannot separate them.

- I chose every change on the same 120 public puzzles and kept no untouched set for a final check.
- The hidden puzzles may need some of the experts that I had removed.
- Scores vary from run to run, and the losses of 0.8 and 2.5 points may partly be chance.

The leading team reached 88 points. A participant in 15th place reported about twice my speed and additional training of the model inside the agent. I came to the question of speed late, and I would start there next time.

## Advice for a similar contest

1. Measure speed and memory on the real machine in the first week.
2. Lock a set of puzzles away and use it only for the final decision.
3. Read the records of failed attempts before changing the model.
4. Repeat every comparison several times. My runs differed by 3 to 4 percentage points with nothing changed.
5. Send the last important entry early. Scoring took about 30 hours at the end.

## Credits

The agent harness comes from Tufa Labs, the model from the Qwen team, the compressed weights from Intel, shared on Kaggle by Daniel Franzen, and the change to the context memory from a contribution to the open project vLLM. The early entries used a public model by the NVARC team. My part was the five agent changes, the selection of experts, further compression of some layers and the measurements.
