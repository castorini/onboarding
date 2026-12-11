# What Should I Do Next?

_December 11, 2026_

This guide is written primarily for undergraduates at the University of Waterloo, but may be broadly applicable to prospective students and others interested in engaging with my research.
Start with [my guide for Waterloo undergraduates](ura.md).

Here, I aim to answer two questions at the same time:

+ What am I looking for in a student?
+ What should I work on?

tl;dr -

+ Demonstrate agency.
+ Be curious. Learn. Explore.
+ Go on side quests.
+ Dive into the rabbit hole.
+ Reproduce something you find cool.

## Onboarding

Make sure you've done the [onboarding](ura.md#initial-screening-and-onboarding), which provides an introduction to modern information retrieval.
Once you've completed the onboarding lessons, you get a Slack invite and are dropped into a channel called `#jarminions` where all the undergraduates hang out.
(There's a story behind the name &mdash; ask me sometime...)

## What Not To Do

At this point, you've been dropped into the `#jarminions` channel and you wonder, what do I do now?

Scroll around the channel:
We use it to coordinate, to figure out what concrete tasks there are, and to decide who's doing what.
It's mostly a free-for-all: Find something of interest and join in!

As it turns out, articulating the negative is easier.
Here's what you shouldn't do:

There are usually a bunch of starter tasks, either in the channel discussions or formalized as issues.
Please don't just point your agent at an issue and say, "close it".
(Or equivalently, copy/paste the Slack discussion into Claude or Codex and say, "do it".)
If it were really that easy, I would just do it myself.
The issues and Slack discussions are missing a lot of nuance that only comes from familiarity with our codebase.
In my experience, your agents are going to generate a lot of slop, so you'll need to go through and do what I call a "de-slopification" pass.
You are responsible for shitty code that your agents write.

But more importantly, if you tell your agent to do everything, you're missing out on an opportunity _to actually learn_.

## What To Do

At the highest level, I would like you to demonstrate agency.
I would like you to take initiative and actually engage with the material at hand, not just prompt an agent.

I want you to be curious.
To learn.
To explore.

Three suggestions to help you operationalize this:

1. Go on side quests.
2. Dive into the rabbit hole.
3. Reproduce something you find cool.

### Go on Side Quests

Use the onboarding lessons and concrete tasks as springboards to go on side quests.
Pursue your curiosity.

For example, the RankLLM onboarding sessions explained different types of rerankers.
Learn about each model in more detail and play with different components:
How much does the prompt matter?
Are there better approaches to listwise reranking? (The answer is "yes".)

Opportunities to learn abound, even for "mundane" or "boring" SWE tasks.
As an example, there was a whole thing (circa December 2026) about `flash-attn` 2.8 not being compatible with the latest version of PyTorch.
Sounds like a typical example of dependency hell, right?
Yes, but it's also an opportunity to learn:
What's this flash attention thing anyway?
And how is it different from "normal" attention?
Do you get the same results?
Etc.
My point here is that there are plenty of opportunities to demonstrate agency and engagement.

### Dive into the Rabbit Hole

The onboarding lessons provide entry points to "well-bundled" functionality, e.g., reranking.
They were designed around abstractions and the idea of progressive disclosure.

Be curious and peel back the layers of abstraction, with the existing codebase as your guide.
For example, in the pointwise reranking lesson, we give you a single command that performs retrieval, reranking, and evaluation in a monolithic manner.
Dig into how each is done.
If you are interested in retrieval, trace back to how retrieval is performed with Pyserini, which provides a starting point to learn more about embeddings.
If you are interested in reranking, dig into where the LLM gets called and what prompt gets used, and how the LLM responses are assembled into a ranking.
You get the picture...

Find something interesting?
Go down the rabbit hole to learn how it's done.
And dive deeper: Ask how that's done.
And so on.

This really is just a variant of the "side quests" suggestion above, but explained from a different perspective.
Perhaps a good way to distinguish the two:
side quests explore adjacent questions; rabbit holes take you deeper into how something works.

### Reproduce Something You Find Cool

Have you come across something interesting in a paper, tweet, or blog post?
Say to yourself, "that's cool, I want to do that too".
Typically, it'll come with a code repo.
And then go and reproduce it.

Why?
At the very least, you'll learn about how it's _actually_ done.

During the process of reproduction, you'll likely discover things you'd like to improve upon.
That provides a starting point for a contribution you might be able to make.
