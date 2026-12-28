---
layout: page
title: Research
subtitle: Machines that decide for themselves, and people who need to understand them.
permalink: /research/
---
More and more decisions are made by machines that plan ahead. A controller
runs a greenhouse, an AI agent books a trip, and a team of agents shares a
larger job. The people who depend on them often cannot tell why something was
done, or whether it went wrong. I work on methods that let people ask, check
and step in.

## Current threads

**AI agents that fail silently.** An agent can stop halfway and still sound
finished. We study how a monitor can notice this, including signals from
inside the model, and how such monitors should be scored fairly.
[Preprint](https://arxiv.org/abs/2610.16661),
[plain-language post](/blog/2026/when-an-ai-agent-fails-silently/).

**Teams of agents.** When several agents or controllers work together, a
decision depends on what each member knows and tells the others. I am
interested in how people can understand and oversee such teams. This work is
in progress. [Background post](/blog/2026/from-one-controller-to-a-team-of-agents/).

**Controllers that explain themselves.** Our ICML 2026 paper combines knowledge
about physics, evidence from the controller's own calculation, and patterns in
the data to explain decisions in greenhouses, buildings and chemical plants.
[Paper](https://arxiv.org/abs/2605.10624),
[walkthrough](/blog/2026/hierarchical-causal-abduction-walkthrough/).

**What-if questions.** People want to know what would have happened with a
different action. The answer has to take into account that the controller would
have reacted. [Introduction](/blog/2026/what-would-have-happened-if/),
[how to review an incident](/blog/2026/rerun-the-controller-after-an-incident/).

**Language assistants for operators.** Growers, engineers and managers can ask
a greenhouse controller about its decisions in English or German.
[Journal paper](https://doi.org/10.1016/j.atech.2025.101041),
[lessons learned](/blog/2026/an-assistant-for-people-who-run-greenhouses/).

**Looking inside language models.** I use probes, sparse autoencoders and
targeted interventions to study what a model represents while it works.
[Post](/blog/2026/mechinterp-reading-constraints/).

## Competitions

I use Kaggle competitions to test ideas about agents under hard limits on time
and memory. The [CV](/cv/) lists selected results. There are write-ups of the
[ARC Prize 2026](/blog/2026/arc-prize-2026-how-we-went-from-30-to-65/) and of the farming game
[Kaggriculture](/blog/2026/what-a-farming-game-taught-me-about-copying/).

## Group context

I work in the Chair of Automatic Control and System Dynamics at TU
Chemnitz, led by Prof. Dr.-Ing. Stefan Streif. The group develops
control-theoretic methods for nonlinear systems, with strong lines of
work in optimal and learning-based control, set-based analysis of
uncertain dynamical systems, and hierarchical, fault-tolerant
control. Application areas include controlled-environment agriculture
and circular bioeconomy, hydrogen and fuel-cell systems, carbon
capture and utilisation, multi-physics systems, AI-driven decision
support for energy and automation, and the automation of railway
operations within the Smart Rail Connectivity Campus. Across these
threads the group keeps the full cycle in view, from system modelling
through robustness analysis to deployment on real hardware. My own
thread belongs to controlled-environment agriculture and AI for decision
support.

## Why this matters

A machine can do well in tests and still be unfit for a working greenhouse,
factory or hospital. People there need to know what it did, why it did it, and
when they should not rely on it. I want my work to make those three things
easier to find out.

For paper-level summaries, see [Publications](/publications/).
