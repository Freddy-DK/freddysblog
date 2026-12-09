---
layout: post
title: "The future of the Web Client"
date: 2026-12-09 05:00:00
categories: ["AI"]
tags: [ "AI", "Business Central", "Web Client", "Agents" ]
permalink: /2026/12/09/the-future-of-the-web-client/
---

For most users, the Web Client *is* Business Central. It is where they spend their day and it is what most people picture when they hear the name.

Moving tasks out of the Web Client is not something new though. For the last 10+ years, tasks have been moving from the Web Client to automation - and with AI and agents, a lot more tasks can now make that same move.

![Delegate](/assets/images/2026-12-09-the-future-of-the-web-client/2026-12-09-09-46-34.png)

So it is natural to ask what the future of the Web Client looks like. Is it time for a refresh? Is it time for a new UI?

Before I give you my take on that, let's have a look at where the Web Client comes from.

## Where does the Web Client come from?

I am not an old Navision dinosaur. I was hired by Microsoft three days before the acquisition of Navision, and my way into NAV went through MBF (Microsoft Business Framework), where I was the Group Program Manager for the client team.

The MBF Client was never meant to be just one client. It was the foundation of a client, which could have multiple frontends and multiple backends.

When MBF was discontinued in 2005, the client team moved to NAV and the MBF Client came along, now with NAV as the backend. In 2006, we showed production floor control running in the new client at Convergence in Munich, and in 2008 it shipped with a Windows frontend as the RoleTailored Client in NAV 2009.

![Production floor control](/assets/images/2026-12-09-the-future-of-the-web-client/2026-12-09-09-32-55.png)

Needless to say that the RoleTailored Client didn't please all users, especially due to usage scenarios like heads down data entry, which was very common at the time.

This is also why the Web Client was never a new client. When it was added in NAV 2013, it was another frontend on the same architecture, and so were the tablet and phone clients that followed. The same architecture drove the Windows, the web and the mobile clients - and when we said goodbye to the Windows client in 2019, the Web Client became *the* client.

The technology underneath has obviously changed a lot since then, but the ground principles of the Web Client today are the same as the ones we built 20+ years ago:

- **The experience is tailored to the role.** You land in a Role Center built around what you do, not around the tables in the database.
- **Pages are described, not drawn.** The developer declares the fields, groups, parts and actions, and the client decides how to show them.
- **A handful of page types.** Lists, cards, documents and worksheets look and behave the same everywhere, so once you have learned one, you know them all.
- **One page, multiple frontends.** A page is defined once and shown on Windows, web, tablet and phone, so adding a new frontend didn't mean rewriting all the pages.
- **Users can personalize** what they see without calling a developer.

For those 20 years, the trend has been to move more and more into the client: Power BI, analysis view, reporting, Gantt charts, POS systems and even a production floor view (never shipped, but we thought it was cool).

## So - is it time for a refresh?

So - is it time for a refresh? Is it time for a new UI?

Frankly, I don't think so, Microsoft should spend their efforts in other places.

![No new UI](/assets/images/2026-12-09-the-future-of-the-web-client/2026-12-09-09-58-31.png)

That is not because the Web Client is perfect, and I am not saying that it shouldn't be improved. I just think that the trend is about to turn. Over the coming years, we will see more and more of the tasks, which today are performed in the Web Client, move somewhere else:

- **Automation.** This transition has been happening for quite some time. Tasks that are repetitive, predictable and structured don't need a person and a page. They don't need an agent either - a deterministic workflow is often cheaper, faster and more reliable.
- **Agents.** This is what Agentic ERP is all about. Tasks that are repetitive, but too variable or unstructured for classic automation (like processing supplier invoices), will be performed by agents, and people will only see the exceptions and the approvals. Instead of opening the Vendor Ledger Entries, you ask which suppliers we should pay today.
- **Small apps or Mobile client.** Tasks where a person still does the work, frequently and focused, will move to small apps created for one specific purpose (like a warehouse picking app) to make the users more efficient.

```mermaid
graph LR
    WC["Tasks performed in<br/>the Web Client today"]

    AUTO["Automation"]
    AGENT["Agents"]
    APP["Small apps or<br/>Mobile client"]
    STAY["Stays in<br/>the Web Client"]

    WC -->|"Repetitive, predictable<br/>and structured"| AUTO
    WC -->|"Repetitive, but variable<br/>or unstructured"| AGENT
    WC -->|"Frequent and focused<br/>work by a person"| APP
    WC -->|"Rare and complex"| STAY
```

What is left in the Web Client is the rare and complex stuff: setting up posting groups, specialist accounting operations and complex troubleshooting. The Web Client becomes the specialist's tool and Business Central becomes the transactional backbone and the system of record, while much of the daily work moves elsewhere.

And if that is where we are going, why spend years building a new UI for tasks that are on their way out of it?

Note that this is my prediction of where things are heading - not a description of what is available today.

## Butler, steward or gardener?

Apps and agents are not all the same. Based on who they serve, they can be a butler, a steward or a gardener:

| | Serves | Example |
|---|---|---|
| **Butler** | One person | My day: my approvals, my customers, my follow-ups |
| **Steward** | Colleagues in the company | Employee requests: expenses, time sheets, purchase requests |
| **Gardener** | Whoever signs up, inside or outside the company | Customer portal: order status, invoices, returns |

Not that long ago, nobody would pay for developing (and maintaining) an app for one single person. But the cost of developing and maintaining these apps and agents is coming down - and this is one of the areas where companies will invest.

## Specialized instead of generalized

In the old days, we would develop an app based on the needs of one customer, and then we tried to move that app up the stack in order to sell it to more people and maximize the outcome of the investment. The price of that was generalization - more setup, more options and a solution that fits everybody a little and nobody perfectly.

With the price of developing apps coming down, this will change as well. People would rather have something specialized than something generalized.

## Customers will need guidance

Which tasks should be automated? Which tasks should be [delegated to an agent](/2026/08/17/which-tasks-should-you-delegate-to-ai-agents/)? Which tasks deserve a small app - and should that be a butler, a steward or a gardener?

Customers will need guidance on these things, and it is extremely important that the BC partner is ready as a sparring partner for the customer, to help them find the right solution. Larger customers might even want an AI advisor next to the AI implementor to split the two roles, so that the one recommending what to build is not the one getting paid to build it.

More on this in upcoming blog posts.

Enjoy

***Freddy***
