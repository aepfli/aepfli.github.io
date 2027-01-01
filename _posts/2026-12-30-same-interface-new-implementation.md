---
layout: post
title: "Same Interface, New Implementation"
tags:
- Agentic Systems
- Organization Design
- Leadership
author:
- Simon Schrottner
excerpt_separator: <!--more-->
date: 2026-12-30 08:00:00 +0100
---

We have started to [discuss with an agent as a group]({% post_url 2026-12-27-a-shared-agent-is-not-a-shared-picture %}).
A team sits in one shared space, prompts together, and implements together.
At the same time every setup can be tuned to one person, with their own agents and their own style of working.

Both move the same thing.
How a team works on the inside is getting cheaper to change and harder to standardize, so what a team agrees on has to sit at its edge, in the interface.

<!--more-->

## Interfaces, not roles

In July I wrote [Program to an Interface]({% post_url 2026-07-02-Program-to-an-Interface %}).
A unit owes the organization a contract, a way to be addressed, a way to raise dependencies, and a way to signal state, and what happens behind that contract is the unit's business.
A standardized role answers the contract by prescribing the implementation, the same concrete class for every team whether it fits or not.

The usual question about agents is which role they take.
I would rather ask how an agent fits the team topology, and whether it changes the interfaces a team has to the rest of the company.

## What stays and what moves

A team still delivers, a team still reports, and a team still supports what it builds.
At that grain nothing changes, which also makes it a cheap thing to say.

The change sits one level down, in the qualities of what crosses the interface.

- **Speed.** Work arrives faster and in different batch sizes, and the caller has to be able to take it.
- **Variance.** A team working with agents fails in different ways than before, and its callers feel that even when the handover looks the same.
- **Verifiability.** A status report partly written by an agent has the same format and a different meaning, until someone says how it was checked.

What a team owes the company stays, and the terms have to be rewritten to cover speed, variance, and verifiability.

## Write it down first

In software, swapping an implementation is safe only when the contract is specified and tested.
Most contracts between a team and its company are neither.
They live in people's judgment, in what everybody knows you don't hand over on a Friday, and an agent knows none of it.

So the interfaces have to be made explicit before the agents arrive.

## When the caller is an agent

The larger change may come from the other side.
Once another unit's agent calls my team, the meeting and the ticket give way to something a machine can read, an API, a spec, a policy.
That changes the interface itself and not only what sits behind it, and I don't know yet how far it goes.

## What to do with the time

Agents free up time in the beginning, at least on paper.
Reviewing, verifying, and fixing what an agent produced can eat a good part of it.

Where time is left, a company can spend it on more features, and for a while that will look like winning.
There is a fair argument for it too, because when features are cheap for everyone, a market that rewards speed may punish the company that slows down to work on itself.

I think hardening wins wherever being wrong is expensive and shows up late.
Without good structure and process, an agentic software development lifecycle only makes a company faster in a direction it does not want to go.
Where a wrong feature is cheap to throw away, shipping more of them may be the right call.

The number I would watch is how much delivered work comes back.

## A frame for decisions

An agent acts on whatever ambiguity it finds, quickly and many times over, where a person might have stopped and asked.
That is why a good framework for decisions, and for how to act inside the company, matters more every month.
It gives people the safety and the freedom to move forward, individually, as a team, as a company, as a unit, wherever the boundaries get drawn.

The best units I worked in knew their goal, knew their boundaries, and knew what was mission critical to their success.
An agent working in such a unit needs the same three things, written down.

If you want someone to sit down with your teams and write down what they owe each other before the agents arrive, [get in touch]({{ '/#contact' | relative_url }}).
