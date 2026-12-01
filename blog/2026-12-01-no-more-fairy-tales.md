---
title: "No more fairy tales"
layout: default
parent: Blog
nav_order: 0.03
permalink: /blog/2026-12-01-no-more-fairy-tales
---

# No more fairy tales

_December 1, 2026_

*We took the children's stories away completely. The model stopped talking like a children's book. It started repeating itself instead.*

[Last time](/blog/2026-11-29-new-words-same-voice) the model learned web pages and forums well by the numbers, and still answered every adult prompt with a mother, a lost ball and "don't worry, I'll help you".

## No battle

Looking at the losses side by side, the problem was obvious. On the children's stories the model scored about 2. On everything else, about 4.2. That is a huge gap: the stories were by far the easiest thing it knew, so whenever it wasn't sure, it slid back into them.

So the idea was simple: remove the easy way out. Train only on adult Italian (novels, web pages, forums and old newsgroups) and keep measuring the stories just to see how much they suffer.

Same rule as always, written down before starting. At least 8 good continuations out of 20 adult openings means the stories were the problem. 5 or fewer means they weren't, or not only.

This time we didn't even build a new dataset. Each source already lives in its own pile, and the new mix is just a recipe on top of them: take these four piles, mix them, shuffle. No copying, no hours of preparation.

## Three nights

6,000 updates, spread over three idle windows of the laptop. The third one was slower: the Mac decided it was a good evening to analyze its photo library and took half the machine.

| | Before | After |
|---|---|---|
| Forums and newsgroups | 4.10 | **3.68** |
| Web pages | 4.19 | **4.11** |
| Library | 4.21 | **4.16** |
| Children's stories | 1.94 | **2.64** |

The adult sources all went down, the forums a lot. The stories went up by 0.7, as expected. The gap went from more than 2 points to 1.4. Closer, not closed.

## The voice is gone

Then we read. Before, five of the twenty adult continuations had a "mamma" in them, five had a "don't worry", five a "happy". Now: zero, zero, zero. The carpenter is at his desk, the teacher at the blackboard, there's a concert and a traffic light. It finally sounds like grown-up Italian.

## And then it gets stuck

Here is the walk in the woods:

> *During a walk in the woods, the two friends found a path they didn't know. They decided to* cross it. The road was long and full of potholes. The road was long and full of potholes. The road was long and full of potholes…

The busy street:

> *…when* you are on the street, you stopped at a traffic light. The light is green, but it isn't. The light is green. The light is green. The light is green…

Nineteen of the twenty do this: one sentence, sometimes a good one, then the same sentence until the end. The children's stories, which used to be its strong suit, went the same way: "She was a three-year-old girl" ten times in a row.

| | Before | After |
|---|---|---|
| Good adult continuations, of 20 | 1 to 6 | **0 to 1** |
| Stuck repeating themselves | 9 | **19** |
| Good stories, of 20 | 11 to 16 | **0 to 2** |

By our rule: 5 or fewer, so taking the stories away is not enough.

## What we learned anyway

The stories were doing two things. They were the easy mode that pulled everything toward fairy tales, and that part is gone now. But they were also the only place where the model was really sure of the next word, and being sure is what let it finish a sentence and move on to a new one. Without them it is a little unsure about everything, and when it always picks the single most likely word, the most likely thing is to say again what it just said.

If we let it pick words with some randomness, the loops almost disappear, and what comes out is adult, varied, and mostly nonsense, with a sensible sentence here and there.

So the next suspect is no longer what it reads, but the loops themselves. The plan we had parked last time is back on the table: teach the writing step to avoid repeating itself and see what's left underneath. That costs no training at all, just a few evenings of code and twelve minutes of reading per try.
