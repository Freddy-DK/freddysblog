---
layout: post
title: "AMD bought Taalas. What if small models can do 90% of the work?"
date: 2026-12-10 19:00:00
categories: ["AI"]
tags: [ "AI", "AMD", "Taalas", "Inference" ]
permalink: /2026/12/10/amd-taalas-and-the-ai-data-center/
---

The AI industry is building data centers at a remarkable pace, and most of that capacity is planned around large models running on dense GPU racks. Here is a question worth asking: if 90% of AI tasks end up being handled by smaller and much faster models, do we need as many of those data centers? Or do we need something else?

![Acquisition](/assets/images/2026-12-10-amd-taalas-and-the-ai-data-center/2026-12-11-07-59-45.png)

[AMD completed its acquisition of Taalas](https://newsroom.amd.com/news/amd-completes-acquisition-taalas-advance-ai-inference-innovation/) on November 17. AMD's [quarterly filing](https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm) valued the cash-and-stock deal at about $2.9 billion, including up to about $1.4 billion in contingent payments. The interesting part to me is what AMD bought: a way to build a chip around a model instead of running every model on the same kind of chip.

## What Taalas demonstrated

A GPU can run a different model tomorrow. That flexibility is valuable, but the GPU has to fetch the model's weights from memory as it runs. Taalas built those weights into the silicon for its [HC1 demonstrator](https://taalas.com/products/). The company reports 17,000 tokens per second per user from its version of Llama 3.1 8B.

### How fast is 17,000 tokens per second?

At that rate, generating 1,000 tokens would take about **60 milliseconds** once generation is underway. That is per user, not the combined output of a rack serving many people. It also isn't the time from submitting a request to getting a usable answer.

For a sense of scale, in December 2026 Artificial Analysis reported roughly **40 output tokens per second** for [GPT-6.2 Astra](https://artificialanalysis.ai/models/gpt-6-2-astra) and roughly **110** for [Claude Fable 5.2](https://artificialanalysis.ai/models/claude-fable-5-2), both at maximum reasoning effort on their regular APIs. Those numbers vary by provider, service tier and reasoning setting. More importantly, its [API benchmark](https://artificialanalysis.ai/methodology/performance-benchmarking/) counts reasoning tokens and measures from the request to the last token, including the wait before the first one. Taalas is reporting a generation rate for a different model and test. Dividing those figures gives you a sense of the scale, but it doesn't tell you how much sooner the *same job* would finish.

The closer comparison is [Taalas's own Llama 3.1 8B chart](https://taalas.com/the-path-to-ubiquitous-ai/). Taalas reports nearly **10× the per-user speed** of the fastest other result in that comparison. Even there, the company says it used lower-precision weights and saw some quality loss compared with the GPU baselines. So for a Business Central bank reconciliation, I'd time from importing the statement until the proposed matches pass the checks, including any tool calls and retries. A model can write faster and still finish the job later.

If a much better model arrives next month, you can't just load its weights onto that same chip, but maybe you don't always want to?

AMD also says, that it plans to develop systems that use Taalas technology alongside its Instinct GPUs.

## What if 90% of the jobs can run on the cheaper model?

There is an interesting example in the 2026 [RouteNLP paper](https://arxiv.org/html/2604.23577v1#S6). In an eight-week customer service pilot, just 9.7% of queries went to the strongest model tier. The two cheapest tiers handled 72%, and the middle tier took the remaining 18.3%. Inference costs were 58% lower than using the top tier for everything, but the share of audited responses rated acceptable fell from 93.8% to 91%. So about 90% of queries bypassed the strongest model in that pilot. That doesn't mean one small model did 90% of the work at the same quality.

## Wouldn't that be perfect?

Imagine a small model that is fast, cheap and reliable enough to handle 90% of the tasks on its own. And when it hits something it can't handle, it knows. It doesn't guess, it hands the task to a frontier model, together with what it has already worked out.

That would give you the best of both worlds. Most answers would come back almost instantly, at a fraction of the cost and energy, and the hard 10% would still get the best model available. You wouldn't have to choose between fast and smart, the system would make that choice for you, one task at a time.

The hard part is the "knows" part. A small model that is wrong and confident is worse than a slow model that is right, because nobody notices until the damage is done. So the escalation has to be built in, not left to the model alone. Use checks that ordinary code can verify, set clear criteria for what counts as done, and send anything that fails them up the chain. The better the small model gets at recognizing what it doesn't know, the more of the work it can keep, and the less often the big model needs to be involved.

## What would that look like in Business Central?

In [Which AI Model Should You Use for Which Task?](/2026/08/23/which-model-should-you-use-for-which-task/), I argued that the more verifiable the task, the cheaper the model you can use. Take bank reconciliation. Business Central already matches the easy statement lines. A small model can take the messy ones, like a payment from a private account or a reference saying "inv 10234 + 10236", and propose a match. Ordinary code then checks that the amounts add up and the entries are still open.

Now a payment of 7,340.00 arrives from a holding company with the text "per agreement". Nothing matches, so the small model escalates to a frontier model with what it found. The frontier model could find the agreed settlement discount across subsidiaries and proposes a split. If that fails too, the line goes to the bookkeeper.

So I'd measure how many **statement lines get matched without calling the stronger model**, not just how many calls each tier handles.

Now imagine 90 out of every 100 complete jobs really can go down the cheap route and meet the same acceptance criteria. That's the scenario I find interesting, not an ERP benchmark or a claim about what Taalas can do today.

I'm well aware that coding and research probably don't belong in that 90%. When an agent is working through a codebase or a long investigation, I'd still want the most capable frontier model I can get. The 90% I have in mind is routine, high-volume work where a mistake is easy to catch, like those statement lines. Tasks where you really don't want a loose cannon.

Say the 90 routine jobs each use one unit of energy on the GPU, and the ten hard jobs each use ten. That's 190 units. If specialized hardware cuts the energy for the routine jobs by a factor of ten, the same workload now takes 109 units, before any extra routing or checking. That's about 43% less, and the ten hard jobs account for 100 of the 109 units. The numbers are made up, but that's the point: the routine work could shrink to a fraction of the energy, while the hard work stays exactly where it is.

## Do we need all those data centers?

A data center isn't built for a particular set of jobs. It's built for capacity, and the capacity being planned today assumes that AI demand keeps growing and that most of it runs on large models on GPUs, with the power and cooling that requires. If most of that work moves to small models on specialized chips, the assumption breaks. Not because there is less work, but because most of the work would need a different kind of hardware.

![No more data centers](/assets/images/2026-12-10-amd-taalas-and-the-ai-data-center/2026-12-11-08-07-38.png)

Frontier models will still need big, flexible clusters for training, for new models and for the hard jobs. But the routine 90% doesn't have to run there. A chip with a small model built in could sit in an ordinary server room, in a smaller regional facility closer to users, or in an appliance next to the business system it serves. Some of the work could move onto PCs and phones. That's a different build-out: fewer giant GPU campuses and more, smaller, cheaper capacity spread out closer to where the work happens.

There are reasons it might not go that way. You can't load a new model onto a chip that has the old one built in. If a better small model arrives every few months, that hardware becomes a write-off, and a GPU that can run whatever comes next looks like the safer bet.

But being stuck with the same model could also be an advantage. Anyone who builds with AI knows that every time the model changes, the behavior changes too, and the prompts, tools and tests around it have to be re-evaluated. For many business tasks, like matching bank statement lines, you don't want the model to suddenly behave differently. You want it to do the same thing tomorrow as it did today. A model that is built into the chip won't change under you.

Specialized hardware also only pays off if it stays busy. So the comparison that matters is **energy and cost per task that actually passes**, including idle time, retries and fallbacks, not tokens per second.

So the question may not be whether we need data centers, but whether we're building the right kind. If most AI tasks can be finished by small, fast models, a build-out sized for running everything on frontier-scale GPU capacity may be built on the wrong assumption. What we may need instead is the right hardware in the right places.

I, for one, will definitely be following what AMD does in this area.

Enjoy

***Freddy***
