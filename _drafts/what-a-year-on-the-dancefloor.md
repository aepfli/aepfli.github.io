---
layout: post
title: "What a Year on the Dancefloor"
tags:
- Personal
- Career
- OpenFeature
- OpenTelemetry
author:
- Simon Schrottner
series: "Dancing the Limbo"
excerpt_separator: <!--more-->
date: 2026-12-10 08:00:00 +0100
---

What a year on the dancefloor.

It started so well, went down in ways I didn't expect, and now it feels like a great new start, with a lot of uncertainty attached.
But hey, the only constant is change.

<!--more-->

## The start

The year began with my team finally fully staffed, and with a setup that worked extraordinarily well for a distributed team.
With the DevCycle acquisition, working together as one bigger team was a massive prospect, and everybody was looking forward to it.

## The drop

Within a short time, the highly functional team stopped working the way it had.
There was no guidance on the merge: who owned what, who was responsible for the team, or the teams, and how to structure any of it.
Worse, it didn't feel like we were supposed to drive it on our own either.
By the end of that phase there was some structure and some way of working, but it never felt like ours.
Four months into the merge came a layoff I didn't see coming.
Four hours earlier, my travel had been approved, and I had booked flights to Portugal and London.

What still stings is that I had been working on moving teams.
When the chance came to take the next step, I felt obligated to take one for the team and stay through the rough patch, thinking there would still be time to move afterwards.
It stings even more that I had said so openly, and the people in charge knew.
They could have at least said something.

I learned a lot from it.
Part of it was about silence, when staying quiet is a good idea and when it definitely isn't.
Looking back, there were moments where I should have spoken up earlier and raised my concerns.
The other part is that sometimes I should look out for myself first, rather than taking one for the team again.
Although, would this really be me?

## Highlights in the middle of it

Even in those troubled months, there were highlights.
KubeCon Amsterdam was the big one, my first time accepted on the main track.
This year I spoke at 13 conferences and 5 meetups across 10 countries, two of those sessions keynotes, and they're all on my [talks page]({{ '/talks/' | relative_url }}).
There was a lot of movement and growth in other areas too.

## Why I keep writing about it

I've written a lot about the layoff lately, starting with [Dancing the Limbo]({% post_url 2026-06-14-Dancing-the-limbo %}), and I still feel I should share where my head is at.
Partly for me, and partly to lower the barrier for others going through the same thing.

## What it made possible

The layoff also let me do things nobody expected me to do.
I wrote a book, [Left of the Loop](https://leftoftheloop.dev).
I'm a developer advocate now, even if a fractional one, for [Flagsmith](https://www.flagsmith.com/).
And I'm still deeply engaged in OpenFeature and OpenTelemetry.

Getting accepted to the KubeCon main track for the third time in a row on these topics, being asked to keynote, and the engagements that followed all give me some backing and a real feeling of achievement.

## The business side

I have prospects, and they're still prospects, but their timelines keep moving further back.
Engaging with them still feels hard.
Right now I'm the one reaching out rather than the one being found, which is okay, but I still need to find the sweet spot where prospects come to me organically.

## A shoutout to Flagsmith

Working with Flagsmith is great.
We're still in the norming phase, figuring out what we want, how we want it, and what the goal should be, but having a partner that reliable at the start of my business means a lot.
They fund some of my OpenFeature work, like the TCK, which is sustainable beyond me and serves the community rather than Flagsmith itself.

## Where the leads come from

Conferences are great for connecting, and I feel like I could find a job through my network easily.
Business relationships are harder to find.
Some opportunities have come out of conferences, just not as many as I hoped.

The most interesting part is where they came from.
Seven of my 13 conferences this year were classic cloud native ones, my home turf, and they brought the fewest leads.
WeAreDevelopers and the [Cloud Native AI Summit](https://www.cloudnative.ai/events/paris) in Paris, run by the conference house FOST, have proven more efficient than any of them.
At WeAreDevelopers I hosted a stage, and my only talk there was a recording on the virtual stage.

## The downside of being a DevRel

As much as I like being at conferences, the vibe, the people, the hallway track, and the endless topics to get into, there's still a downside to all of it.
Half the time, it feels like I'm traveling.
I take the train within Europe whenever I can, which is good for the environment and [not always cheap]({% post_url 2026-10-01-tuition-paid-in-train-tickets %}), and it adds to my travel time.
To get to Paris, I took a night train to Zürich and a TGV from there, roughly 15 hours.
I slept through part of it, but it adds up.

Do I want to miss conferences?
Certainly not.
I'm having fun, and I feel like I've built a genuine brand, around me with the lederhosen and the straw hat, and around the Orange Case.
Let's see how long I want to keep this up, and when the travel time starts to outweigh the fun and the engagement.

## What I still miss

What's missing are the regular team syncs where we'd throw ideas around.
I haven't found a way yet to go as deep as you can with workmates who share the same topic.

## Three projects to learn from

I'm trying to improve anyway.
Right now I have three big projects running, mainly to learn, and some of them are turning into OpenFeature contributions:

- **Provider test conformance kit (TCK).** Funded by Flagsmith and [already merged for Java](https://github.com/open-feature/java-sdk-contrib/pull/1830), and I'll finalize this one. Go, Python, and JavaScript are next, the suite has already found 12 defects, five of them fixed, and the [status board](https://claude.ai/artifact/HMSv1xRnHSgTUyUjXged4U) tracks all of it.
- **flagd-evaluator.** A central Rust core, compiled to WebAssembly so other languages can use it.
- **OpenFeature relay.** A relay inspired by the OpenTelemetry Collector builder.

The last two are learning platforms for me first.

## A one-man show

With agentic programming, I'm blazing through these projects, developing, learning, and improving all of them, sometimes in parallel.
For now I still feel like I'm learning and not just steering the clanker, but that might change.

I wrote [a book]({{ '/series/left-of-the-loop/' | relative_url }}) about why this goes wrong when it's one person.
Working alone, I can't even test what I wrote there, let alone focus on it.
I'm a one-man show, fast, maybe too fast, and effective, but maybe also ignoring things I already know, for the sake of laziness and the feeling of speed.

It works.
I'm building some incredible pieces of software, or at least PoCs with great outcomes, and I hope to bring the first of them into play soon.

## Heading to Barcelona

[The Orange Case](https://orangeca.se) is heading to Barcelona too, for KubeCon EU 2027.
It's an orange hard-shell suitcase with a Raspberry Pi 5 inside, running JoustMania, the motion-controller party game I keep coming back to.
Same game.
Same telemetry.
Same chaos.
Only the observability backend changes.

Every backend gets the same data through one OpenTelemetry Collector, and each challenge asks one question.
Can you see the swing before a knockout?
How deep can a trace go?
Can you join the AI game master's decisions with the game itself?
Nothing gets ranked, it's a way to compare observability backends by playing.

I'm also trying to [host the party myself]({% post_url 2026-09-18-still-dancing %}) this time, if I find the sponsors.
[Top Out](https://orangeca.se/top-out/) would be a climbing night for up to 100 people from the cloud native community, on 17 March in a climbing gym all to ourselves, under the Orange Case name.

## The future is still blurry

On the one hand, I want to keep having an impact as a thought leader.
On the other, I can see that I need to settle down a little and think about my priorities.
How do I build a sustainable income that lets me live the way I used to, without putting even more time in?
What are my focus areas?
What should I do?

## Where I stand

What matters most right now is that I'm growing, I'm learning, and I'm moving forward one step at a time.
My footprint keeps increasing, even if the business hasn't caught up with it yet.
Now my project ideas need me to pull through, to commit and deliver.
