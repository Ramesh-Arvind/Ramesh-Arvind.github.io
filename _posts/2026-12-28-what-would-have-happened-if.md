---
layout: post
title: "What would have happened if we had acted differently?"
date: 2026-12-28 05:25:00 +0100
description: "What-if questions are easy to ask and easy to answer wrongly when an automatic controller is involved. A room, a window and a thermostat show why."
subtitle: "What-if questions are easy to ask and easy to answer wrongly when an automatic controller is involved. A room, a window and a thermostat show why."
reading_time: "5 min read"
tags: [Causality, Control, What-if questions]
---

After something goes wrong, people ask what-if questions. A grower asks whether the crop would have stayed dry if the vents had opened an hour earlier. A doctor asks whether a patient would have been stable with a smaller dose. These questions are how we learn from the past.

Answering them is harder when a machine was in charge, because the machine reacts. This post explains the difficulty with an example from home. The numbers are invented to keep the arithmetic simple.

## A window and a thermostat

A room has a heater with a thermostat set to 21 degrees. At six in the evening somebody opens a window and forgets it. The room cools down. The thermostat notices and runs the heater at full power until eight. At eight the room is at 17 degrees.

Now we ask what would have happened with the window closed.

One way to answer is to take the record of the evening and change only the window. The record says that the heater ran at full power from six to eight. With the window closed and the heater at full power, the calculation gives a room at 27 degrees.

That answer is wrong, and everybody who owns a thermostat knows it. With the window closed the room would have stayed warm, and the thermostat would have turned the heater down. The room would have been at about 21 degrees.

The mistake was to keep the old reactions of the thermostat in a new situation. Those reactions belonged to the evening with the open window.

## Letting the controller decide again

A better answer comes from letting the thermostat live through the changed evening. This follows three steps that are well known from the work of Judea Pearl on cause and effect.

1. **Learn from what happened.** Use the record to work out the conditions of that evening that we did not choose, such as the cold outside and small disturbances.
2. **Change one thing.** Close the window in the calculation and leave the other conditions as they were.
3. **Play the evening forward.** At every moment the thermostat sees the new temperature and makes its own new decision.

For a thermostat this is easy. Many modern controllers plan ahead. They look at a weather forecast and work out the best actions for the next hours, then repeat this every few minutes. To answer a what-if question for such a controller, the planning has to be repeated at every step of the changed day. This takes more computing time, and it needs a good model of the building or the greenhouse.

## Why this matters outside of engineering

Automatic decisions are now part of heating systems, factories, insulin pumps and online shops. When one of them is part of an incident, somebody has to say what caused it. If the reactions of the machine are treated as fixed, a harmless event can look guilty and an important one can look harmless.

I use the same idea in my work on greenhouses. When a grower asks what would have happened, the answer should come from a controller that was allowed to react. When the model is too uncertain to support an answer, the system should say so.

What-if questions with reacting machines are an old topic in control engineering and a lively one in research on causality. I find it useful to keep the thermostat in mind whenever I read a sentence that starts with "if only we had".
