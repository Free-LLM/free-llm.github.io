---
title: "New words, same voice"
layout: default
parent: Blog
nav_order: 0.04
permalink: /blog/2026-11-29-new-words-same-voice
---

# New words, same voice

_November 29, 2026_

*We fed the model the kind of Italian it had never seen: web pages, forums, old newsgroups. It learned them well, by the numbers. Then we asked it to write, and it still answered like a children's book.*

[Last time](/blog/2026-11-27-wider-but-not-wiser) a wider model came out better on every loss and no better at writing. The rule said: stop making it bigger, look at the data.

## The idea

Our test for adult Italian is twenty everyday openings: a recipe, crossing a busy road, an old letter found in a drawer, a phone ringing just as you leave. The model kept turning them into children's stories, with a mother, a girl called Lilia and "a kind man", often looping on one sentence until the end.

That made sense. Until now it had read two things: children's stories translated into Italian, and a library of adult novels. Nobody in either of them explains how to make soup.

So the guess was: it's the register. Give it plain, everyday adult prose, and the openings should start to work. We wrote down in advance what would count. At least 8 of the 20 adult openings had to be good, from 1 to 5 before, for the guess to be right. At 5 or fewer the guess is wrong.

## The new menu

We built a new mix:

| Source | Share |
|---|---|
| Children's stories | 1/6 (was 1/2) |
| Library of novels | 1/3 |
| Web pages (cleaned Italian web text) | 1/3 |
| Forums and old Usenet newsgroups | 1/6 |

Then 6,000 updates, about 26 hours of idle laptop over Saturday and Sunday night.

## By the numbers, it worked

The loss measures how surprised the model is by text it hasn't seen (lower is better):

| | Before | After |
|---|---|---|
| Web pages | 4.84 | **4.19** |
| Forums and newsgroups | 5.16 | **4.10** |
| Library | 4.38 | **4.22** |
| Children's stories | 1.87 | **1.94** |

The new kinds of text went down a lot, the forums by more than a whole point. The stories went up a little, which was the price of reading three times fewer of them. For the first thousand updates they actually got worse fast, then slowly came back.

## By reading, it didn't

Then we read the writing. Here is the soup:

> *Per preparare una zuppa semplice bastano poche verdure, acqua e un pizzico di sale. Dopo aver lavato e tagliato le verdure,* la zuppa è pronta. La zuppa è pronta e la zuppa è pronta. La zuppa è pronta e la zuppa è pronta…

And so on to the end. The phone:

> *…sollevò la cornetta e* disse: «Pronto?». «Sì, sono io». «Pronto?». «Pronto?». «Pronto?»…

Something has changed: the loops are no longer story clichés but the plain sentence the opening was asking for. The voice, though, is the same. The snow outside Marta's window turns into Marta losing her ball. The coach of a team that lost says "don't worry, I'll help you find your team".

| | Before | After |
|---|---|---|
| Good adult continuations, of 20 | 1 to 5 | **1 to 6** |
| Stuck repeating themselves | 8 | **9** |
| Good stories, of 20 | 13 to 17 | **11 to 16** |

Only one of the twenty, two friends following an unknown path to a stream full of fish, is clearly good. Five more are good only if you're generous. By the rule we wrote before starting, the guess was wrong: the missing register is not the main reason.

The stories lost a bit too. The strict count is 11, and our rule says to flag anything under 13. With only twenty stories that's within the noise, but we flag it anyway.

## So what is it?

The model has clearly learned what web pages and forums look like: it's much less surprised by them. It just doesn't use that when it writes. Asked to continue a sentence, it picks the most likely next word every time, and that path still leads into the same few habits and loops.

So the next suspects are how it trains and how it writes. Two ideas: training on longer, whole documents instead of chopped pieces, and discouraging repetition while it generates. Which one comes first is still to be decided.

## On the side

The reading took twelve minutes. Last time it took almost four hours. The model now remembers what it has already read within one piece of text, instead of rereading everything for every new word, and it writes exactly the same words as before, only much faster. That alone makes the next experiments a lot cheaper to judge.
