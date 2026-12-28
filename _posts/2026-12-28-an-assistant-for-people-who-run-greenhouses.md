---
layout: post
title: "An assistant for people who run greenhouses"
date: 2026-12-28 05:10:00 +0100
description: "A greenhouse computer makes many decisions a day. I work on an assistant that explains them in words people use."
subtitle: "A greenhouse computer makes many decisions a day. I work on an assistant that explains them in words people use."
reading_time: "4 min read"
tags: [Greenhouse, Explainable AI, Language Models]
---

A modern greenhouse has a computer that controls heating, vents, cooling and carbon dioxide. A planning controller can look at the weather forecast and choose actions that keep the plants healthy at low cost. It makes many decisions a day and explains none of them.

At TU Chemnitz I work on an assistant that people can ask. They type "Why did the heating start at four in the morning?" and get an answer in plain language, in English or German. The published part of this work is described in our [journal paper from 2025](https://doi.org/10.1016/j.atech.2025.101041). Here are some lessons from building it.

## One fact and three readers

Different people ask the same question for different reasons.

A grower wants to know whether the plants are fine and whether something needs to be done. An engineer wants to see which limit was close and what the controller expected. A manager wants to know what the decision cost.

The facts behind the three answers have to be the same. Only the words and the amount of detail may change. This sounds obvious, and it takes a lot of care. A friendly sentence for the grower can easily say slightly more than the data support.

## Numbers from the controller, words from the model

Language models write well, and they sometimes invent things. For a machine that controls a real place this is dangerous. The numbers in an answer should therefore come from the records and calculations of the controller. The language model helps with the wording.

Checking is still needed. "The temperature rose because the sun came out" contains a claim about a cause, and a claim like that can be wrong even when both numbers in it are right.

## Reading the answers

Automatic tests are useful, and I run many of them. They missed problems that I noticed within a minute of reading. An answer can contain every expected number and still be confusing. It can answer a question that nobody asked.

I now test many different days and kinds of weather, and I read the answers one by one. A single good demonstration says very little, because every system looks clever on a day its builder has chosen.

## Saying that something is not known

People trust an assistant more when it admits a gap. If the records do not contain the answer, the assistant should say so and tell the reader what is missing. A confident guess may please somebody once, and it costs trust when it turns out to be wrong.

These lessons go beyond greenhouses. Many machines will soon explain themselves in friendly sentences. The people who depend on them deserve sentences that are true.
