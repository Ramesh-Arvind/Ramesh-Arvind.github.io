---
layout: post
title: "What a farming game taught me about copying winners"
date: 2026-12-28 05:08:00 +0100
description: "In the Kaggriculture contest I copied strong players move by move. The write-up of a result in the middle, and of what better teams did."
subtitle: "In the Kaggriculture contest I copied strong players move by move. The write-up of a result in the middle, and of what better teams did."
reading_time: "5 min read"
tags: [AI Agents, Kaggle, Games, Write-up]
---

Kaggriculture was a Kaggle contest in 2026 in which programs played a farming game against each other. Each program ran a farm, bought and sold goods and tried to end with more money than its opponent. My entry finished in 531st place among 10,148 teams. This is a write-up of a method that worked for a while and then reached its limit.

## The idea

The contest published recordings of games. The rules of the game were known, so a game could be recalculated exactly on my own computer. My plan was to take the moves of a strong player from a recording and let my program play the same moves again.

The copies were perfect. In four games that I checked, all 2,876 turns were identical to the original. Early in September this was enough for place 382 among about 7,400 teams.

## The limit

The same copy that had won most of its games at the start won fewer and fewer as the contest went on. The opponents became stronger, and my program could not answer them. It played the same farm whatever happened on the other side.

Meanwhile the best teams had moved to programs that react. When I replayed the recorded moves of the leading player, they won only about one game in ten in my tests. The strength was in the decisions, and a list of moves does not contain the decisions.

## Two mistakes in between

**An automatic process without a lower limit.** I built my own sequence of moves with a search method and let a script send in a new version every day. The script compared each version only with the one before it. The versions were all weak, and my place fell to 3,144 before I stopped it. The script should have compared them with my best older entry.

**A test that measured the wrong thing.** In September I replaced both of my active entries. One of the new ones had won 77 percent of the games in my offline test, against 40 percent for the old one. In the live contest the new ones were clearly worse, and I took them back on the next day.

The numbers of the test were right. The opponents in it were recordings, and recordings do not react. The new entries were good against weak opponents and lost against strong ones. My test had turned all opponents into weak ones, and I had not noticed it.

## What better teams did

Several teams used the same public recordings in another way. They trained a neural network to choose a move for each situation, with the strong players as teachers. Such a program can react to a situation that it has never seen in exactly this form. Teams with one or two graphics cards reached places 4 to 7 with this approach.

One of them reported an important detail. The recordings contain the moves that a player asked for, and the game does not carry out all of them. Training on the moves that were really carried out made their program much stronger.

I had the data and the simulator for this. I had also written down that copies reach a limit. I read that sentence as a fact about the contest, and it was a fact about my method.

## What I keep from it

1. **Learn the decision, and do not copy the sequence.** A sequence fits one game. A decision rule fits many.
2. **Test against opponents that react.** This holds for every agent that works with people or with other agents.
3. **Compare with the best older version.** Comparing only with yesterday allows a slow decline that nobody sees.
4. **Treat a limit as a signal.** When a method stops improving, it is time to test a different one.

The fourth point came up again in the [ARC Prize](/blog/2026/arc-prize-2026-how-we-went-from-30-to-65/), where changing the method brought far more than tuning it.
