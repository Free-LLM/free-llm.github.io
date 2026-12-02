---
title: "Under the loops"
layout: default
parent: Blog
nav_order: 0.02
permalink: /blog/2026-12-02-under-the-loops
---

# Under the loops

_December 2, 2026_

*We taught the model's writing step not to repeat itself. The loops vanished overnight. What was underneath was not what we hoped.*

[Last time](/blog/2026-12-01-no-more-fairy-tales) the model stopped sounding like a children's book and started saying the same sentence over and over. The obvious question: if we simply forbid the repetition, is there a decent writer hiding underneath?

## Two small rules

No training this time, only a change to how the model picks words. Two options, both well known:

- **A repetition penalty.** Every word already used gets a little less likely to be picked again. We tried a light one and a stronger one.
- **A ban on repeated triples.** Any three-word sequence that already appeared can't appear again.

Both are off unless you ask for them, so everything we measured before stays the same. Then we reran our two reading tests on three versions of the model: the one trained without stories, the one with fewer stories, and the older one that read half stories, half novels. Nine combinations, about two hours of night.

## The loops are gone

With the stronger penalty, or with the ban on triples, not a single one of the 20 adult openings looped, on any of the three models. Before, between 8 and 19 of them did. That part worked perfectly.

## And underneath...

The models that had read children's stories turned out to be writing... children's stories. Once they can't loop, they tell tidy little tales: the soup opening becomes "Lilia was happy she had helped her mum", the losing team gets "Don't worry, I'll help you find your ball". Fluent, often consistent, and completely off the point.

The model without stories writes grown-up Italian: a police inspector, a notary, a dark room, a telephone call. But it loses the thread within two sentences. "She answered without answering." A man introduces himself as Fabrizio, then says he's Mario. One continuation ended with a forum signature: "Thanks everyone for your help... See you soon".

A few are really good. The best one, for the teacher drawing a circle on the board:

> *…Then he took a ruler and* started writing: "My name is A." The teacher stood up, looked at his drawing and said: "It's lovely!" And so he made his first appearance in the world of school.

But across all nine combinations the honest count is 0 to 3 good continuations out of 20. Our target is 16.

## What it means

The loops were hiding the problem, not causing it. Under them there were two different shortcomings, depending on what each model had read: the wrong voice, or the right voice without a story to tell.

So the next step has to teach the model to hold a thread for a few sentences. One idea we're looking at is learning from a much larger model: instead of only being told "the next word was *soup*", the small model sees which words the big one would have considered, and how likely each was. That's how the best small models of the last years have been trained, and it squeezes more out of the little data we have. First we'll check that a big model actually writes good Italian on our test sets.
