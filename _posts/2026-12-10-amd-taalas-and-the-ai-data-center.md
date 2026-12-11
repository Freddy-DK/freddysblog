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

### How fast is 17,000 tokens per second?

At that rate, generating 1,000 tokens would take about **60 milliseconds** once generation is underway. That is per user, not the combined output of a rack serving many people. It also isn't the time from submitting a request to getting a usable answer.

For a sense of scale, in December 2026 Artificial Analysis reported roughly **40 output tokens per second** for [GPT-6.2 Astra](https://artificialanalysis.ai/models/gpt-6-2-astra) and roughly **110** for [Claude Fable 5.2](https://artificialanalysis.ai/models/claude-fable-5-2), both at maximum reasoning effort on their regular APIs. Those numbers vary by provider, service tier and reasoning setting. More importantly, its [API benchmark](https://artificialanalysis.ai/methodology/performance-benchmarking/) counts reasoning tokens and measures from the request to the last token, including the wait before the first one. Taalas is reporting a generation rate for a different model and test. Dividing those figures gives you a sense of the scale, but it doesn't tell you how much sooner the *same job* would finish.

The closer comparison is [Taalas's own Llama 3.1 8B chart](https://taalas.com/the-path-to-ubiquitous-ai/). Taalas reports nearly **10× the per-user speed** of the fastest other result in that comparison. Even there, the company says it used lower-precision weights and saw some quality loss compared with the GPU baselines. So for a Business Central invoice, I'd time from submitting the document until a draft passes the checks, including any tool calls and retries. A model can write faster and still finish the job later.

The demo doesn't tell us how much electricity it takes to finish the same job, to the same standard, with real traffic. And if a much better model arrives next month, you can't just load its weights onto that same chip. AMD says it plans to develop systems that use Taalas technology alongside its Instinct GPUs.

## What if 90% of the jobs can run on the cheaper model?

There is an interesting example in the 2026 [RouteNLP paper](https://arxiv.org/html/2604.23577v1#S6). In an eight-week customer service pilot, just 9.7% of queries went to the strongest model tier. The two cheapest tiers handled 72%, and the middle tier took the remaining 18.3%. Inference costs were 58% lower than using the top tier for everything, but the share of audited responses rated acceptable fell from 93.8% to 91%. So about 90% of queries bypassed the strongest model in that pilot. That doesn't mean one small model did 90% of the work at the same quality, and it doesn't tell us how much electricity was saved.

## What would that look like in Business Central?

In [Which AI Model Should You Use for Which Task?](/2026/08/23/which-model-should-you-use-for-which-task/), I argued that the easier it is to catch a mistake, the cheaper the model you can use. Take a supplier invoice. A small worker model can extract the invoice number, currency and line amounts into a draft. Ordinary Business Central code can check for duplicates, recalculate totals and match the lines against the purchase order and receipt. There is no reason to ask a model to do those checks.

Now suppose the same invoice includes a note about a partial shipment and a credit that was agreed in a separate email. A stronger model might piece together the documents and explain why the amounts don't match. If it can't establish what happened, the invoice goes to a person. Posting and releasing payment still follow the normal approval rules.

You could run nine out of ten **model calls** on the cheap model and still need the strong one to finish that invoice. So I'd measure how many **invoice drafts pass the same checks without calling the stronger model**, as well as how many calls each tier handles. Those numbers tell you different things about the hardware you'll need.

Now imagine 90 out of every 100 complete jobs really can go down the cheap route and meet the same acceptance criteria. That's the scenario I want to explore, not an ERP benchmark or a claim about what Taalas can do today. And 90% of the jobs doesn't mean 90% of the electricity.

Say the 90 routine jobs each use one unit of energy on the GPU, and the ten hard jobs each use ten. That's 190 units. If specialized hardware cuts the energy for the routine jobs by a factor of ten, the same workload now takes 109 units, before any extra routing or checking. That's about 43% less, and the ten hard jobs account for 100 of the 109 units. The numbers are made up, but that's the point: you need to know what each group costs before you can size the data center.

## What would we build differently?

I would expect a mix of hardware. Keep big, flexible clusters for training, new models and the harder inference jobs. Put predictable, high-volume workloads on specialized hardware where it can stay busy long enough to earn its keep. Some of that capacity could sit in regional data centers closer to users or business systems if that cuts latency or helps keep data in the right place.

That changes what you plan for: how many dense GPU racks you need, where you reserve power and cooling, and how much flexible capacity you keep for peaks and fallbacks. If a specialist model needs replacing every few months, or the machines sit idle half the day, the economics can swing back toward GPUs. I'd compare **energy and cost per task that actually passes**, including idle time, retries and fallbacks, and check latency at peak load. Tokens per second won't tell you any of that on their own.

Would we end up using less electricity? Maybe for the same workload. But if it gets cheap enough to check *every* invoice instead of sampling a few, or to have agents monitoring thousands of workflows, we'll run jobs that we wouldn't have run before. The [IEA's work on energy and AI](https://www.iea.org/reports/key-questions-on-energy-and-ai) looks at both sides of that equation: more efficient hardware and growing use. The build-out could change substantially even if total power demand keeps rising.

So before ordering the next rack, I'd take a representative sample of the work and find out which tasks a cheap model can finish, which still need a big one, and which shouldn't use a model at all. The answer to that question seems like a better starting point for a data center than the assumption that every job needs the best GPU you can buy.

Enjoy

***Freddy***
