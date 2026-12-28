---
layout: post
title: "When an AI agent fails without saying so"
date: 2026-12-28 05:50:00 +0100
description: "Some AI agents stop halfway and still sound finished. Our new preprint looks at how to notice this, and at how such monitors should be scored."
subtitle: "Some AI agents stop halfway and still sound finished. Our new preprint looks at how to notice this, and at how such monitors should be scored."
reading_time: "5 min read"
tags: [AI Agents, Monitoring, Interpretability]
---

Imagine that you ask an assistant to change a flight booking. It looks up the booking, checks the rules, writes a polite reply and ends the conversation. The reply sounds complete. The booking was never changed.

An AI agent is a language model that can use tools, for example a database, a calendar or a payment system. When ordinary software fails, it usually leaves a trace such as an error message. An agent can fail with no trace at all. It stops early and answers in fluent sentences. We call this a silent failure.

Stefan Streif and I studied silent failures in a preprint, [Structural Baselines Matter for Agent Failure Detection and Attribution](https://arxiv.org/abs/2610.16661). This post explains the main ideas for readers who do not work on AI.

## Two jobs for a monitor

A monitor is a second system that watches the agent. It can do two jobs. The first job is detection, which means deciding whether a run failed. The second job is attribution, which means finding the step where the failure could no longer be avoided.

Both jobs matter in practice. A company that runs thousands of agent tasks a day cannot read all of them. It needs a short list of runs that a person should check, and a hint about where to look in each run.

## A very simple rule that scores well

We compared monitors with a rule that needs no intelligence. The rule always says that the last step was the decisive one. It never reads what the agent did.

In our agent data this rule was right in 67 to 96 percent of the cases. The reason lies in the way the test data are labelled. Many failed runs are runs in which the agent gave up, and the label for giving up usually sits near the end. For failures where we could confirm the decisive step by running the task again, the same rule fell to almost chance level.

A medical comparison may help. Suppose that a test for a rare disease is right in 95 percent of all patients. That sounds impressive until you learn that 95 percent of the patients are healthy. A doctor who always says "healthy" gets the same score without looking at anybody.

We therefore suggest reporting how much a monitor adds to the best simple rule. With this correction, the methods we tested added nothing on the runs in which the agent gave up. Several published systems still kept a clear advantage on other test sets.

## Looking inside the model

A language model does its work with long lists of numbers, called activations. They are the internal state of the model while it reads and writes. We tested whether these numbers tell us something about failure that the text does not show.

On our agent benchmark they did. A monitor that compared the internal state with the states of successful runs did better than text similarity and better than the length of the run. It learned only from successful runs, so nobody had to collect and label failures first.

## Limits

Most agent runs in a good product succeed. When failures are rare, even a useful monitor raises many false alarms. Our advice is to use such a monitor for sorting. It can put the most suspicious runs at the top of the list, and a person makes the decision.

Most of our evidence on detection comes from one family of language models and a small set of tasks. A monitor of this kind needs a fresh test for every new model and every new kind of work.

The full study, with all test sets and numbers, is on [arXiv](https://arxiv.org/abs/2610.16661).
