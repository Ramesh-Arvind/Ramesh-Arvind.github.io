---
layout: post
title: "Where did the agent go wrong?"
date: 2026-12-28 05:30:00 +0100
description: "People like to point to the one step that ruined a task. For AI agents we tried to find that step by running tasks again, and often there was none."
subtitle: "People like to point to the one step that ruined a task. For AI agents we tried to find that step by running tasks again, and often there was none."
reading_time: "4 min read"
tags: [AI Agents, Evaluation, Causality]
---

When a project fails, somebody asks which decision ruined it. The same question comes up when an AI agent fails at a task. The record may show thirty steps, and a developer wants to know which one to look at.

In our [preprint on agent failures](https://arxiv.org/abs/2610.16661), Stefan Streif and I looked for that step with a method that needs no opinion. This post explains the method and what we found.

## Running the story again

We used a public test in which an agent serves customers of an invented airline or shop. The agent can look things up and change entries in a database. At the end, a program compares the database with the correct result.

This allows a simple experiment. Take a failed run and stop after the first step. Can the task still be completed from here? If it can, go one step further and ask again. The first step after which success is out of reach is the decisive one.

Think of a cake. As long as the eggs are in their shells you can still change the recipe. Once salt has gone into the batter in place of sugar, no later step will save the cake.

## Most failures had no such step

We checked 596 failed runs. Only 66 of them, about 11 percent, had a step after which success was out of reach. In the others the agent had stopped too early. It handed the customer to a person or said goodbye, and the task could still have been finished.

For those runs, asking for the wrong step is a little unfair. Nothing had been broken. Something was missing at the end.

The share also depended on the situation. In the airline tasks it was much higher than in the shop tasks, and it changed again when we used a different language model for the agent.

## Why this matters for tests

Researchers build collections of failed runs in which one step is marked as the mistake. Programs are then scored by how often they find the marked step. If the agent simply stopped, the mark is usually placed near the end, because it has to go somewhere. A program that always names the last step will then look very good without having understood anything.

We suggest that every such collection should say how many of its failures have a decisive step that can be confirmed. The number tells readers what a score on that collection means.

## Using this in practice

For anybody who builds agents, the result suggests two questions about a failed run, in this order.

1. Could the task still have been finished at the end? If so, look at why the agent stopped. Its instructions or its budget are good places to start.
2. If not, which step closed the door? Then look at what the agent knew just before it.

The two cases need different repairs. The method also has a limit. It works when a task can be run again from any point and when success can be checked by a program. Many tasks in real life allow neither, and finding causes there remains hard.
