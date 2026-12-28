---
layout: post
title: "Rerun the controller, do not replay its commands"
date: 2026-12-28 05:48:00 +0100
description: "Two ways to ask what caused an incident give two different answers. A cold night, a wrong forecast and a heater show the difference."
subtitle: "Two ways to ask what caused an incident give two different answers. A cold night, a wrong forecast and a heater show the difference."
reading_time: "5 min read"
tags: [Causality, Control, What-if questions]
---

Something goes wrong in a building at night, and in the morning an engineer opens the log. It lists the temperatures, the weather forecast and every command that the controller sent. The engineer wants to know what caused the problem.

A common way to find out is to change one entry in the log and compute the night again. There are two ways to do this second step, and they answer different questions. I work on this topic for greenhouses and buildings. An [earlier post](/blog/2026/what-would-have-happened-if/) introduces the idea with a window and a thermostat. This one looks at incidents. The examples are invented to keep things simple.

## Replay and rerun

In a **replay**, the old commands stay as they are. The heater does in the new calculation exactly what it did in the real night, at the same minutes and with the same power.

In a **rerun**, the controller is switched on again inside the calculation. It sees the changed situation and decides anew at every step.

Replay is popular because it is easy. The commands are already in the log, and nobody has to run the controller's software again. It answers the question "What would have happened if the controller had been blind to the change?" After an incident, people nearly always want to know something else. They want to know what the real system would have done.

## A cold night

Imagine a room that is kept at 21 degrees. A cold spell arrives at midnight, the heater works harder, and the room stays at 21 degrees. Did the cold spell matter for the temperature of the room?

Replay takes away the cold and keeps the strong heating. The calculated room becomes far too warm. The conclusion would be that the cold spell protected the room from overheating.

The rerun takes away the cold, and the controller heats less. The room stays at 21 degrees. The cold spell made no difference to the temperature. It made a difference to the heating, and so to the energy bill.

A good controller hides disturbances from the thing it protects. The trace of the disturbance is found in the effort of the controller. Whoever looks only at the temperature will miss it, and whoever uses replay will find a cause that was never there.

## A forecast that was wrong

Controllers that plan ahead bring a second difficulty. Suppose that the forecast promised a hard frost at four in the morning. The controller began to heat at two. The frost never came.

What caused the heating at two? The weather at four cannot be the answer, because it had not happened yet and turned out mild. The cause was the forecast that the controller had read. The log therefore has to keep two things apart, namely the forecast at the time of the decision and the weather that came later. If only the real weather is stored, the most important witness is missing.

## A recipe for incident reviews

1. **Say exactly what is to be explained.** "The heater ran above 70 percent at two o'clock" is a clear event. "The night went badly" is too vague to test.
2. **Work out the hidden conditions of that night.** The difference between the model and the log shows disturbances that nobody measured. They stay the same in the new calculation.
3. **Change one input.** This can be the weather, the forecast or a setting.
4. **Run the real controller again** from that moment on, with the same software and the same limits.
5. **Compare the event.** If it disappears, the changed input made a difference.

This recipe follows the three steps of Judea Pearl's what-if reasoning, which are to learn from the record, to change one thing and to predict again. The controller is treated as part of the world that reacts.

## When the honest answer is "we cannot tell"

A rerun needs a model of the building, and every model is a little wrong. If the room would have reached 17.9 degrees and the limit is 18, a small model error is enough to turn the answer around. In such a case the tool should say that the question cannot be decided. An answer is worth giving when the margin is clearly larger than the error of the model.

## Where else this matters

Trading programs, insulin pumps, delivery planning and AI agents all react to what they see. If one input had been different, their later steps would have been different too. An AI agent that receives another tool result will write another next message. Keeping its old messages and changing only the tool result describes a run that this agent would not have produced.

The habit I recommend is short. Before you accept a sentence of the form "without X this would not have happened", ask whether the machine was allowed to react in the calculation.
