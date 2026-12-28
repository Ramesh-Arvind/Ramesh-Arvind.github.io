---
layout: post
title: "Why the heating starts before it is cold"
date: 2026-12-28 05:15:00 +0100
description: "A controller that plans ahead often acts before anything seems wrong. Explaining such an action means explaining a future that never happened."
subtitle: "A controller that plans ahead often acts before anything seems wrong. Explaining such an action means explaining a future that never happened."
reading_time: "4 min read"
tags: [Explainable AI, Control, Greenhouse]
---

It is a quarter to eight on a cold morning. The greenhouse is at almost 22 degrees, which is comfortable for the plants. The heating switches on. A grower who sees this may think that the computer has made a mistake.

This example comes from our [ICML 2026 paper](https://arxiv.org/abs/2605.10624) with Zühal Wagner and Stefan Streif. The post explains the idea without mathematics. A [longer walk through the paper](/blog/2026/hierarchical-causal-abduction-walkthrough/) is also on this blog.

## The reason lies in the future

The controller in this greenhouse plans ahead. It has a weather forecast and a model of the building. The forecast for the next hours says 5 degrees outside and no sun. According to the model, the greenhouse would fall to 17.5 degrees by half past ten without heating. The lower limit is 18 degrees. With heating it stays at about 20 degrees.

So the controller heats now to prevent something that would happen later. Because it acts, the cold never arrives, and nobody sees the reason for the action. People do the same when they take an umbrella on a dry morning.

## Why common explanations miss this

Many tools explain a computer's decision by listing the inputs that mattered most at that moment. In a case like ours, such a tool may answer that the heating runs because it is cold. This sounds plausible and leaves out the important part, which is the forecast and the limit.

## Three kinds of evidence

Our method collects evidence from three sources before it writes an explanation.

1. **The controller's own calculation.** It shows which limits were putting pressure on the decision.
2. **Knowledge of physics.** Heating warms the air, and open vents usually cool it. An explanation that contradicts this is thrown out.
3. **Patterns from the past.** The records show, for example, that a drop in the outside temperature is often followed by heating about two hours later.

The method then runs a test. It takes the action away in the calculation and looks at what would have happened. If a limit would have been broken, the action was needed, and the explanation can say so.

When we removed any one of the three sources, the explanations became about a third less accurate. Each source seems to know something that the others do not.

## What is still open

The explanations agreed better with those of human experts than the explanations of a widely used general tool did. There is still a lot of room for improvement. Without adjustment to a particular building the accuracy was modest, and the experts who rated the explanations often disagreed with each other. Actions based on a forecast remained the hardest ones to explain.

We also have not shown yet that growers make better decisions with these explanations. That needs a study in working greenhouses, and I consider it one of the most important next steps.

For everyday life, one lesson is enough. When a planning machine does something strange, ask what it was trying to avoid.
