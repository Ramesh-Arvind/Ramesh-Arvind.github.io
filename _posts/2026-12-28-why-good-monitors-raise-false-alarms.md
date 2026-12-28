---
layout: post
title: "Why a good monitor still raises many false alarms"
date: 2026-12-28 05:20:00 +0100
description: "A monitor for AI agents can work well in a test and still be wrong about most of its alarms. Counting a thousand runs shows why."
subtitle: "A monitor for AI agents can work well in a test and still be wrong about most of its alarms. Counting a thousand runs shows why."
reading_time: "3 min read"
tags: [AI Agents, Monitoring, Evaluation]
---

Suppose that a company lets AI agents handle a thousand customer requests a day. An AI agent is a language model that can use tools, for example to change a booking. Most requests go well. A few fail, and the agent does not notice. The company installs a monitor that raises an alarm when a run looks suspicious.

How many of the alarms will be right? The answer surprises many people. I use the monitor from our own study as the example.

## Counting a thousand runs

In our [preprint on agent failures](https://arxiv.org/abs/2610.16661) we tested a monitor that finds about 63 of 100 failed runs. In return it also raises an alarm for 10 of 100 successful runs. We can turn this into a day at the company.

Let 50 of the 1,000 runs fail. The monitor finds about 32 of them. The other 950 runs are fine, and one in ten of these causes an alarm as well. That makes 95 false alarms. The team receives 127 alarms, and only one in four points to a real failure.

Now let the agent become better, so that only 10 of the 1,000 runs fail. The monitor finds about 6 of them and still raises 99 false alarms. Only about one alarm in seventeen is right.

The monitor did not change between the two days. The agent improved, and the alarms became less reliable.

## The same effect in medicine

Doctors know this from screening for rare diseases. When very few people are ill, even a careful test finds more healthy people with a suspicious result than ill people. For this reason a positive screening result leads to a second examination before anybody starts a treatment.

## What helps in practice

**Use the monitor to sort.** A person who can check 20 runs a day should see the 20 most suspicious ones. The monitor decides the order, and the person decides what happened.

**Choose the alarm level by the time people have.** A stricter setting gives fewer false alarms and misses more failures. The right balance depends on how many alarms a team can really read.

**Ask how common failures were in the test.** Many test collections contain as many failed runs as successful ones, or more. The share of correct alarms looks much better there than it will in daily use.

**Keep the alarms on record.** If a monitor quietly drops a failed run, somebody should be able to find that out later.

## A question to ask

When somebody presents a monitor with an impressive score, one question is worth asking first. Out of a hundred alarms on a normal day, how many will be real? If nobody has worked that out, the most useful number is still missing.
