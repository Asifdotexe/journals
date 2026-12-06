---
layout: post
title: "Reproducing: Deep Residual Learning for Image Recognition"
author: Asif Sayyed
date: 2026-12-06
excerpt: This blog is just documenting my understanding of the paper and just verbatim things I do while reproducing it.
tags:
  - reproduce-papers
  - learning
---

### What is the paper about?

The paper that I am going to discuss today is called [Deep Residual Learning for Image Recognition](https://arxiv.org/pdf/1512.03385) and it points out one interesting issue with neural networks, that issue being the degration problem.

Now the term degration problem sounds imposing, but what does it really mean?

What that means is, when a deep neural network starts converging, it will end up degrating the accuracy instead of getting better with more layers.

This is shown nicely in Figure 1. in the paper:

![Training and testing error](../assets/notes_assets/reproduce-papers/deep-residual-fig-1.png)

Now how could this happen? Let's rule out the obvious non-offenders:

1. This isn't happening because of over fitting, because as we see in the graph above, the training and testing results both show that a 56-layer model is clearly lamer than a 20-layer.

2. Nope, the culript isn't vanishing or exploding gradients {% sidenote "vanish-or-explode" %} The signal either just shrank and died (became near zero), which resulted in early layers just dropping out (stopped learning) or they blew up to NaN as it multiplied across a lot of layers {% endsidenote %} because this paper makes it clear that their deep plain networks were using Batch Normalization
