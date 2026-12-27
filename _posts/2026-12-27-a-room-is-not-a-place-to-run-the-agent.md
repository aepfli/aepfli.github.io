---
layout: post
title: "A Room Is Not a Place to Run the Agent"
tags:
- Agentic Systems
- Left of the Loop
- Software Engineering
author:
- Simon Schrottner
excerpt_separator: <!--more-->
date: 2026-12-27 08:00:00 +0100
---

[Pi Roam](https://pi.dev/roam) came out last week, and it is a good idea.
People and agents share one space, with canvases, live documents and roles from viewer to admin.
Nobody asked me whether this solves what [my book](https://leftoftheloop.dev) is about, so I asked myself.

I haven't used it.
I read the [docs](https://docs.earendil.com/pi/latest/roam), so take what follows as the test I'll apply, not a verdict.

<!--more-->

The book has a test for when a team should stop and build the picture together first.
A probe is better than a session when three things hold.
The loop is short, the cost of being wrong is bounded, and the wrongness is visible when it arrives.
If one of them fails, the decision needs the room before the agent runs.

Put a shared agent space against those three.

For a prototype, all three hold.
The thing runs in minutes, a wrong turn costs an afternoon, and you can see it's wrong by looking.
Five people steering one agent is fine here.
Being wrong together is cheap, and I'd use it.

The trouble starts when the second or third fails.
The agent [agrees with whoever wrote the last message]({% post_url 2026-06-26-The-Ever-Agreeing-Genie %}).
With five people prompting it, it agrees with all five, and it settles their disagreements somewhere in the transcript, where nobody sees them.
The room existed to bring that disagreement out loud.
A wrong question also passes through the build looking fine, which is what [JoustMania](https://orange-case.github.io) taught me with a feature that worked and was wrong about what it recorded.

So the line is not prototype against product.
A prototype that carries a decision you can't reverse fails the test, and a task deep inside a product can pass it.
The trigger is the decision, not the stage.

None of this keeps the agent out of the room.
A team can use it together as a tool, to sketch three options, to draw the picture while people talk, or to show where two requests contradict each other.
There the agent works for the conversation, and the people still have to say yes to each other.
The trouble only starts when its output stands in for that yes.

What I think these tools are good for:

- Making the room cheaper to get into, for teams spread across time zones and offices.
- Giving a team a shared surface to think on, before anything runs.
- Prototyping, where the three conditions hold.

What they can't do is make anyone say what they haven't written down.
They also can't tell you to stop, and they can't answer for the result.
A roles system says who may act.
Nothing in it says who has to agree.

I'll keep the test and update the tools.
Ask me again once I've run a real session in one.
