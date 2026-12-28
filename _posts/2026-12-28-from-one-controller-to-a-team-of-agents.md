---
layout: post
title: "From one controller to a team of agents"
date: 2026-12-28 05:44:00 +0100
description: "I started with one controller in one greenhouse. Now I also work on teams of AI agents, and many of the questions feel familiar."
subtitle: "I started with one controller in one greenhouse. Now I also work on teams of AI agents, and many of the questions feel familiar."
reading_time: "4 min read"
tags: [AI Agents, Multi-agent Systems, Control]
---

My research began with a single controller in a greenhouse. It looks at the weather forecast and decides about heating, vents and carbon dioxide. My task was to explain its decisions to the people who work there.

Over the last year I have moved towards teams of AI agents. This post describes why the step was smaller than it sounds, and which questions I find interesting. The studies themselves are still in progress, so I describe the questions here and leave the results for the papers.

## What a team of agents is

A single AI agent is a language model that can use tools. In a team, several agents share a job. One may plan, one may search for information, one may write, and one may check. They talk to each other in messages, much like colleagues in a chat.

Engineers have worked with teams of machines for a long time. Power plants share one electricity grid. Warehouses, shops and factories pass orders along a chain. Every machine sees only a part of the whole and has to act on what the others tell it.

## What carries over from control

**Looking ahead.** A planning controller acts today because of something it expects tomorrow. People who see only today find the action strange. Agents that plan show the same behaviour.

**Sharing something limited.** Machines may share a power line. Agents may share a budget, a tool or the attention of one human supervisor. In both cases the choice of one member changes what is sensible for the others.

**Asking for reasons.** A grower wants to know why the vents opened. The manager of an agent team wants to know why an order was placed. A useful answer has to be true, short and in the language of the person who asked.

**Checking the checker.** Many teams contain an agent that marks the work of the others. It is worth asking how good that marking is. A checker can reject correct work, accept wrong work, or react to the style of a text more than to its content. A strict-looking checker still needs a test of its own.

## What is new

Agents talk in ordinary language, and this makes them easier to read and harder to trust. A message can sound clear and leave out the part that matters. Two agents built from the same model may also share the same blind spots.

There is one more difference that I find exciting. With language models we can look at the internal state while they read a message. In our [preprint on silent failures](/blog/2026/when-an-ai-agent-fails-silently/) this internal state helped to notice failed runs of a single agent. Whether such signals help people to oversee a whole team is an open question that several groups are now working on.

## Where I want to go

I would like people to be able to ask a team of machines what it did and why, and to get an answer they can check. The greenhouse stays with me on this path. It is a good test, because plants do not care how convincing an explanation sounds.

If you work on agent teams, on monitoring or on control, I would be happy to hear from you.
