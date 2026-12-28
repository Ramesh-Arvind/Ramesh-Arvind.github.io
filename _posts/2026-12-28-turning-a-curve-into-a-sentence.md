---
layout: post
title: "Turning a curve into a sentence"
date: 2026-12-28 05:05:00 +0100
description: "A greenhouse controller plans the climate for a whole day as a set of curves. Our 2025 paper looks at how to say the same thing in words."
subtitle: "A greenhouse controller plans the climate for a whole day as a set of curves. Our 2025 paper looks at how to say the same thing in words."
reading_time: "3 min read"
tags: [Greenhouse, Language Models, Time Series]
---

A planning controller for a greenhouse produces curves. One shows the temperature it wants over the day, one the humidity and one the carbon dioxide. An engineer reads them at a glance. Many growers would rather hear a sentence such as "The temperature rises during the morning and falls slowly after sunset."

In a [paper from 2025](https://doi.org/10.3389/fagro.2025.1536998), Kiran Kumar Sathyanarayanan, Nadja Bauer, Stefan Streif and I built a system that writes such texts. The paper is free to read. Here is the idea.

## Finding the moments that matter

A curve for one day has many points, and most of them are boring. A good description mentions the moments when something changes. The first step is therefore to find these moments automatically.

This is harder than it sounds. A method that looks for long trends misses short peaks. A method that reacts to every small movement reports far too much. We combined two statistical methods. One groups similar changes, and the other is made for rare and extreme values. Short peaks matter in a greenhouse, because they can belong to a real event such as a sudden change in the weather.

## From facts to text

The second step writes down the facts in fixed sentences, with the time, the direction and the size of each change. The result is detailed and tiring to read.

In the third step a language model shortens this text into a summary. It receives the finished facts and does not have to read the curve itself. I still like this order of work. Calculation comes first, and language comes last.

## What we did not know at the end

Finding the right moments remained difficult. Our combined method did better than the established method we compared it with, and it still missed changes that a person would mark.

We compared the summaries with the detailed texts by an automatic measure of similarity in meaning. This shows whether a summary stays close to its source. It does not show whether a grower finds it useful. In the paper we named tests with people as an important next step.

A description of a curve tells you what will happen. Growers soon ask the next question, which is why. The [work on explanations](/blog/2026/why-the-heating-starts-before-it-is-cold/) and the [assistant for greenhouses](/blog/2026/an-assistant-for-people-who-run-greenhouses/) deal with that question.

## Beyond greenhouses

Curves are everywhere, in hospitals, power stations and fitness watches. Many people who depend on them were never trained to read them. A careful sentence can help, as long as the numbers behind it are calculated and not guessed.
