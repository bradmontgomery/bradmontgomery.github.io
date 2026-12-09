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
description: "A reflection on my thoughts from this year's AWS re:Invent"
markup: md
url: /blog/takeaways-from-2026-reinvent/
aliases:
- /blog/2026/12/09/takeaways-from-2026-reinvent/

---

> _Every system is perfectly designed to get the results it gets._

I'm home and not quite recovered from re:Invent -- I picked up the flu, but that's another matter. This year's re:Invent
was full of new product announcements, lots of cool companies in the expo showing off their wares, and lots of people talking
about their new ways of working.

I'm excited about some of the product launches, but it's the latter that most intrigues me because, as software practitioners,
we are (and have been) in a very new world with AI. I think we're just starting to figure it out.

## Product Launches

Let's talk about some of the cool things I saw first. You've undoubtedly seen this news already, but these are the things
that struck me.

- [Amazon Ergo](https://aws.amazon.com/products/ergo/): A new, open-weight model tuned for efficiency on Trainium. It's not the best, but it's Good. It's fast. And
it's cheaper than a lot of other FMs. I've still not gotten a chance to play with it, but I'm excited to do so. I think
this kind of model could be a key solution for nascent software factories.
- [AWS Context](https://aws.amazon.com/data/context/): I've previously spent time building RAG solutions, and it's tough. Everyone I work with is trying to understand
the best ways to manage context for agents, agentic systems, and software factories. I got the impression that this is what
Amazon has been using internally, and now they've released it to the world. I hope it's as good as I think it is.
- Stateful [Bedrock Guardrails](https://aws.amazon.com/bedrock/guardrails/): If any of these snuck by, it's probably this one. Stateful guardrails give AWS Bedrock
guardrails a little more context, so that they can better intuit whether what they're catching is accurate or not. This *should*
help with false positives. I've been involved in trying to build robust guardrails, and the end result is that you just can't do much
because your guardrails are either too weak or catch too many things, frustrating users. This isn't GA yet, but I hope
it rolls out soon.
- [AWS Greenlight](https://aws.amazon.com/greenlight) & [Project C2](https://aws.amazon.com/ai/agentic-ai/c2/): Prior to this year's re:Invent, I wasn't familiar
with the science of Automated Reasoning. I still need to learn more. However, I know that the big challenge facing software
teams of the future is _Product Validation_ -- how do you ensure your software factory has built the thing you wanted it to build?
This is the aim of Project C2 -- mathematically prove your software. Based on the talks and demos, it's already been used
to find key flaws and very hard-to-find bugs in large systems. I hope to see more tools like this -- not just from AWS, but
more widely -- to help build better, more resilient and trustworthy systems in the future.
- [Cursor](https://cursor.com): Huge shoutout to the Cursor team. They've been trying to figure out "multiplayer mode" for software development, and
the tools they've created look great. We're not using them at my _day job_, but I think the work they're doing is really really good.
- Docker: Docker's new [sandboxing](https://www.docker.com/products/docker-sandboxes/) capabilities are incredibly important -- especially if you're training, testing, or evaluating models
and need strong sandboxing capabilities.


## The Software Factory Is Here

The resounding theme of re:Invent was "software factories". I know there's tons of hype around all-things-AI, but I was
lucky enough to be able to attend the AI-DLC Keynote, panel and workshop to better understand how others in the industry
have adopted the model of a "software factory" -- defined loosely here as: letting the agents build autonomously in the cloud,
while you and your team provide direction, input, and feedback. NOT an engineer driving a single session of a Claude/Codex/Cursor/Copilot, etc.

The customer panel was moderated by Ramesh Jetty (AWS AI Engineering), with Kelsey Dutton (Sr. Director, PGA TOUR),
Daleth Hildebrand (AVP Technical Program Management, Benevity), Andrew Hyde (VP Software Engineering, Disney), and
Shikhar Kwatra (Head of Partner Applied AI Engineering, OpenAI). Four very different organizations, but their stories
rhymed -- and almost every one of them started with org design, not tools:

- **PGA TOUR** isn't traditionally known as a tech org, but it's becoming one. They _started_ with a reorg, because how
you're organized determines how your outcomes work. Their leadership put it well: "we're not looking for horsepower,
we're looking for brain power." They've also shifted teams from _product_ expertise to _domain_ expertise -- domains
cross products, so teams have naturally become more collaborative.
- **Benevity** ran a bunch of early workshops that failed. They failed a lot, and learned a lot. Then they changed
everything at once: a reorg, new product ownership, agile principles instead of Scrum/SAFe, and teams rotating across
products (and owning the on-call pager for a while). Maybe not the right move for everyone, but it worked, and many of their
developers are a lot more satisfied with their work. I got to chat with Daleth afterward, and the advice was simple:
start with one simple thing you can change _now_.
- **Disney** has 10k+ engineers, so they couldn't just get everyone in a room and try it out. Handing out tools first
created a Wild West, so they did a reset: focus on enabling the workforce, measure everything, and kill what doesn't
work. Their dashboards started out tracking all kinds of activity and now focus on _outcomes_ like cycle time. Their teams are also much smaller now,
and built around product + design + engineering. They changed "code owners" to "code maintainers," opened up every repo
internally for contributions, and built an _AI readiness framework_ that rates each repo on whether agents can actually
work effectively in it.
- **OpenAI**'s advice was the most direct: experiment with the tools, keep learning, keep measuring -- and start with
evals and KPIs.

Our old friend _Conway's Law_ shows up again and again and again. If I heard one thing, it was this: you have to intentionally organize
your teams to be effective, and to see the real gains of software factories. I think this -- not AI adoption -- is the key
challenge we face going forward (assuming [we figure out the misalignment problem](https://claude.ai/artifact/2GXdsqWvW2GCVLP3sCa826)).

I'm also intrigued by the tools I learned about at re:Invent to help frame our thoughts around this:

- The [AVA (Agentic Value Accelerator)](https://github.com/aws-samples/sample-agentic-value-accelerator) framework: an
open-source AWS platform for taking agents from idea to governed production on Bedrock AgentCore. It's built specifically
for financial services -- the industry of my _day job_ -- so it caught my eye. Its five pillars (Plan, Build, Secure, Operate,
Govern) start with a maturity assessment and an operating model, not code.
- The [AI-DLC (AI-Driven Development Lifecycle)](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)
framework: AWS's methodology for agents and people working together as a team. The keynote boiled it down to six lessons:

    1. method beats tool
    2. faster coding moves the bottleneck
    3. context decides quality
    4. autonomy is earned in stages
    5. measure outcomes (not activity)
    6. scaling needs an operating model

  The idea that stuck with me most was "two loops, joined by one decision": a _Discovery_ loop
  (building the right thing: signals → working backwards → prototype → validate) feeds an
  explicit _commit, pivot, or park_ decision, and only then does the AI-DLC loop (building it right: inception →
  construction → operation) kick in. Otherwise, you just build the wrong thing faster.

  AWS has open-sourced the
  [workflows](https://awslabs.github.io/aidlc-workflows/) ([GitHub](https://github.com/awslabs/aidlc-workflows)), and
  they work with Claude Code, Kiro, Codex, Cursor, Copilot, and more.


The primary capabilities that support this way of working are:

1. Metrics. We have to learn to measure.
2. Feedback loops. We have to apply those measurements to our systems to provide feedback.
3. Validation.

### Validation Is Hard

We *must* learn how to describe "what good looks like".

We *must* learn how to communicate that to our peers, our customers, stakeholders, and colleagues.

We *must* learn how to bake this into our feedback loops. One of my favorite sessions was Morgan Lunt's talk on how Anthropic
ships code -- they've built a super-simple eval framework to help them with this. I'm pretty sure this was a direct quote
from his talk:

> "An engineer's job now is to run experiments quickly and cheaply to deliver business objectives."

## On Systems Thinking

It's quite fortunate for me that I've been re-reading parts of _Learning Systems Thinking_ by Diana Montalion. I think everything
in this book resonates more now. Self-awareness, shifting perspectives, designing feedback loops, modelling together, and
systems leadership are all HUMAN SKILLS that I believe will be the cornerstones of effective software development in the future.

If you haven't read it, check it out.

---

🦉 _This post was written in collaboration with Claude Opus 5.5, an AI model by Anthropic._
