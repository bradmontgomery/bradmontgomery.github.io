---
date: '2026-12-09 18:01:23.766355+00:00'
title: Takeaways from 2026 re:Invent
draft: false
tags:
- ai
- programming
- tools
- community
slug: takeaways-from-2026-reinvent
description: 'A reflection on my thoughts from this year's AWS re:Invent'
markup: md
url: /blog/takeaways-from-2026-reinvent/
aliases:
- /blog/2026/12/09/takeaways-from-2026-reinvent/

---

> _Every system is perfectly designed to get the results it gets._

I'm home and not quite recovered from re:INvent -- I picked up the flu but that's another matter. This year's reinvent
was full new product announcements, lots of cool companies in the expo showing off their wares, and lots of people talking
about their new ways of working.

I'm excited about some of the product launches, but it's the latter that most intriques me because, as software practitioners,
we are (and have been) in a very new world with AI. I think we're just starting to figure it out.

## product launches

Let's talk about some of the cool things I saw first. You've undoubtedly seen this news already, but these are the things
that struck me.

- Amazon Ergo: A new, open-weight model tuned for efficiency on Trainium. It's not the best, but it's Good. It's fast. And
it's cheaper than a lot of other FM's. I've still not gotten a chance to play with it, but I'm excited to do so. I think
this kind of model could be a key  solution for nascent software factories.
- AWS Context: I've previusly spend time building RAG solutions, and it's tough. Everyone I work with is trying to understand
the best ways to manage context for agents, agentic systems, and software factories. I got the impression that this is how
amazon did this internally, and now they've released it to the world. I hope it's as good as I think it is.
- Stateful Bedrock Guardrails: If any of these snuck by, it's probably this one. Stateful guardrails gives you AWS Bedrock
guardrails a little more context, so that they can better intuit whether what they're catching is accurate or not. This *should*
help with false positives. I've been involved in trying to build robust guardrails and the end result is that you just can't do much
because you're guardrails are either too week or catch too many things, frustrating users. This isn't GA yet, but I hope
it rolls out soon.
- AWS Greenlight & [Project C2](https://aws.amazon.com/ai/agentic-ai/c2/) -- Prior to this year's re:Invent, I wasn't familiar
with the science of Automated REasoning. I still need to learn more. However, I know that the big challenge facing software
teams of the future is _Product Validation_ -- how do you ensure your software factory has built the thing you wanted it to build?
This is the aim of Project C2 -- mathematically prove your software. Based on the talks and demos, it's already been used
to find key flaws and very hard to find bugs in large systems. I hope to see more tools like this -- not just from AWS, but
more widely -- to help build better, more resilient and trustworthy systems in the future.
- Cursor: Huge shoutout to the cursor team. They've been trying to figure out "multiplayer mode" for software development, and
the tools they've created look great. We're not using them at my _day job_, but I think the work they're doing is really really good.
- Docker: Docker's new sandboxing capabilities are incredibly important. Especially if you're training, testing, or evaluating models
and need strong standboxing capabilities.


## the software factory is here

The resounding theme of re:INvent was "software factories". I know there's tons of hype around all-things-AI, but I was
lucky enough to be able to attend the AI-DLC Keynote, panel and workshop to better understand how others in the industry
have adopted the model of a "software factory" -- defined loosly here as: Letting the agents built autonomously in the cloud,
while you and your team provide direction, input, and feedback. NOT an engineer driving a single session of a Claude/Codex/Cursor/Copilot, etc.

TODO: Insert panelists and a brief description

Our old friend Conway's Law shows up again and again and again. If there's one thing I heard: You have to intentially organize
your teams to be effective, and to see the real gains of software factories. I think this -- not AI adoption -- is the key
challenge we face going forward (assuming [we figure out the misalignment problem](https://claude.ai/artifact/2GXdsqWvW2GCVLP3sCa826)).

I'm intrigued by the tools I learned about at reinvent to help frame our thoughts around this:

- The AVA framework (TODO: insert descritpion & links)
- The AI-DLC framework (TODO: insert description & links) & [workflows](https://awslabs.github.io/aidlc-workflows/).

The two capabilities that support this:

1. Metrics. We have to learn to measure.
2. Feedback loops. We have to apply those measurements to our systems to provide feedback.


The final part: validation.

We *must* learn how to describe, "what good looks like".

We *must* learn how to communicte that to our peers, our customers, stateholders, and colleagues.

We *must* learn how bake this into our feedback loops. One of my favorite sessions was with Morgan Lunt from anthropic,
and how they just created a super-simple eval framework to help them with this. I'm pretty sure this was a direct quote
from his talk:

> - "An engineer's job now is to run experiments quickly and cheaply to deliver business objectives."

## On systems thinking

It's quite fortunate for me that I've been re-reading parts of _Learning Systems Thinking_ by Diana Montalion. I thinke everything
in this book resonates more now. Self-awareness, Shifting perspectives, desigining feedback loops, modelling together, and
systems leadership are all HUMAN SKILLS that I belive will be the cornerstones of effective software development in the future.

If you haven't read it, check it out.
