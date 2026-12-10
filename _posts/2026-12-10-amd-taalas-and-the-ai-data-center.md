---
layout: post
title: "AMD bought Taalas. What if small models can do 90% of the work?"
date: 2026-12-10 19:00:00
categories: ["AI"]
tags: [ "AI", "AMD", "Taalas", "Inference" ]
permalink: /2026/12/10/amd-taalas-and-the-ai-data-center/
---

If you are building an AI data center today, here is a question worth asking: how many of the jobs it will run actually need your most capable model?

[AMD completed its acquisition of Taalas](https://newsroom.amd.com/news/amd-completes-acquisition-taalas-advance-ai-inference-innovation/) on November 17. AMD's [quarterly filing](https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm) valued the cash-and-stock deal at about $2.9 billion, including up to about $1.4 billion in contingent payments. The interesting part to me is what AMD bought: a way to build a chip around a model instead of running every model on the same kind of chip.

## What Taalas demonstrated

A GPU can run a different model tomorrow. That flexibility is valuable, but the GPU has to fetch the model's weights from memory as it runs. Taalas built those weights into the silicon for its [HC1 demonstrator](https://taalas.com/products/). The company reports 17,000 tokens per second per user from its version of Llama 3.1 8B.

That is a speed measurement for one model in one test. [Taalas says](https://taalas.com/the-path-to-ubiquitous-ai/) it reduced the precision of the weights and saw some loss of quality compared with its GPU benchmarks. The demo doesn't tell us how much electricity it takes to finish the same job, to the same standard, with real traffic. And if a much better model arrives next month, you can't just load its weights onto that same chip. AMD says it plans to develop systems that use Taalas technology alongside its Instinct GPUs.

## What if 90% of the jobs can run on the cheaper model?

Let's use Business Central as an example. A small model might be able to read a routine supplier invoice and turn it into a draft. Business Central can check the vendor, the totals and the purchase order with ordinary code. An invoice that doesn't match, or one that comes with unfamiliar terms, can go to a more capable model or to a person. The model still doesn't get to release a payment.

Now imagine that, across a real workload, 90 out of every 100 AI tasks can go down the cheap route and meet the same acceptance criteria. That's a what-if, not a claim about what Taalas can do today. And 90% of the tasks doesn't mean 90% of the electricity.

Say the 90 routine jobs each use one unit of energy on the GPU, and the ten hard jobs each use ten. That's 190 units. If specialized hardware cuts the energy for the routine jobs by a factor of ten, the same workload now takes 109 units, before any extra routing or checking. That's about 43% less, and the ten hard jobs account for 100 of the 109 units. The numbers are made up, but that's the point: you need to know what each group costs before you can size the data center.

## What would we build differently?

I would expect a mix of hardware. Keep big, flexible clusters for training, new models and the harder inference jobs. Put predictable, high-volume workloads on specialized hardware where it can stay busy long enough to earn its keep. Some of that capacity could sit in regional data centers closer to users or business systems if that cuts latency or helps keep data in the right place.

That changes what you plan for: how many dense GPU racks you need, where you reserve power and cooling, and how much flexible capacity you keep for peaks and fallbacks. If a specialist model needs replacing every few months, or the machines sit idle half the day, the economics can swing back toward GPUs. I'd compare **energy and cost per task that actually passes**, including idle time, retries and fallbacks, and check latency at peak load. Tokens per second won't tell you any of that on their own.

Would we end up using less electricity? Maybe for the same workload. But if it gets cheap enough to check *every* invoice instead of sampling a few, or to have agents monitoring thousands of workflows, we'll run jobs that we wouldn't have run before. The [IEA's work on energy and AI](https://www.iea.org/reports/key-questions-on-energy-and-ai) looks at both sides of that equation: more efficient hardware and growing use. The build-out could change substantially even if total power demand keeps rising.

So before ordering the next rack, I'd take a representative sample of the work and find out which tasks a cheap model can finish, which still need a big one, and which shouldn't use a model at all. The answer to that question seems like a better starting point for a data center than the assumption that every job needs the best GPU you can buy.

Enjoy

***Freddy***
