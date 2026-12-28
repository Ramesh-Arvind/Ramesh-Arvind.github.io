---
layout: post
title: "Five habits for testing AI agents"
date: 2026-12-28 05:40:00 +0100
description: "A good demonstration says little about an AI agent. These five habits give a more honest picture."
subtitle: "A good demonstration says little about an AI agent. These five habits give a more honest picture."
reading_time: "4 min read"
tags: [AI Agents, Evaluation, Practice]
---

It is easy to be impressed by an AI agent. You give it a task, it plans, uses its tools and returns with a result. Then you give it the same task on the next day and it fails.

I have tested agents in research, in competitions and in an assistant for greenhouses. The habits below come from this work, and partly from its mistakes. None of them needs special knowledge.

## 1. Run the same task several times

Language models usually contain some chance. The same agent can solve a task in the morning and miss it in the afternoon. One run is an anecdote. Before believing that a change has helped, repeat the old and the new version and look at how much the results vary on their own. Small improvements often disappear at this point.

## 2. Compare with something simple

A score means little without a comparison. In our [study of agent failures](/blog/2026/when-an-ai-agent-fails-silently/), a rule that always names the last step was right in most cases on several data sets. Without that rule, we could have mistaken a weak method for a strong one. It helps to look for the simplest rule that could work before building anything clever.

## 3. Lock some tasks away

Whoever improves an agent on the same tasks for weeks will fit it to those tasks. This happened to me in the [ARC Prize](/blog/2026/what-four-small-gpus-taught-me-about-agents/), where my last changes helped at home and did not help in the contest. A set of tasks should stay closed until the end. Looking at it often turns it into practice material.

## 4. Read the records

Numbers show that something went wrong. The record of a run often shows what it was. In the ARC Prize, about a quarter of my agent's attempts used up their budget without handing in a program. In other attempts, long answers were cut off. In a table of scores both look like a wrong answer, and each needs a different repair.

## 5. Check the result in the world

An agent can report that a booking was changed. The database shows whether it was. Whenever possible, test the state of the world after the run and give no credit for the closing message. Fluent language is what these models are best at, so it is weak evidence that the work was done.

## One more thought

These habits are old. Laboratories repeat measurements, use control groups and check their instruments. Agents talk like colleagues, and that makes it tempting to judge them by conversation. They are still systems that we measure, and the old rules serve us well.
