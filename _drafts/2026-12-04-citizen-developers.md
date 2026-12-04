---
title: "The Ideas Guy and the Execution Guy Are One Person"
date: 2030-01-01 00:00:00 -0600
permalink: /posts/ideas-guy-execution-guy/
categories: [AI, Security]
tags: [ai-lab, security, vibe-coding, governance, opinion]
draft: true
description: "A comic says AI gave us more builders and fewer buyers. On my project the ideas guy and the execution guy are the same person, and security still answers with no."
---

> **TL;DR**
>
> - A comic keeps going around LinkedIn: three rows of stick figures — ideas, execution, usage. After AI the idea row fills the panel and usage shrinks to a handful of people.
> - I agree that production outran consumption, but the row that broke is the line between the ideas guy and the execution guy. They are the same person now.
> - The part nobody names is the citizen developer: no development training, no application security training, and code running in production. Security keeps answering with no, and the work happens anyway.

I kept crossing the same comic on LinkedIn this month. Two panels, three rows of stick figures. Before AI: a few people with ideas, more people executing them, a large crowd consuming the result. After AI: the idea row fills the panel, execution stays about the same, and usage is four stick figures and white space. It says everybody produces and almost nobody is left to buy.

![Comic: before and after AI, the idea row explodes and usage shrinks to four figures](/assets/img/posts/ai-idea-explosion-rishi-agarwal.jpg)

<small>"AI Idea Explosion: Fewer Consumers, More Ideas", published by <a href="https://www.linkedin.com/posts/rishi3195_ai-futureofwork-share-7491276282039705600-G88T/">Rishi Agarwal on LinkedIn</a>. Every copy I found runs without the artist's name.</small>

I agree with that reading, and I think it names the wrong change. The row that broke is the line between the person with the idea and the person who executes it. They are the same person today, and the arrangement is turning into the normal way teams build instead of a hack somebody got away with.

## The numbers on my side

My current project has people from different domains in the same room. None of them has shipped software for a living. Every one of them can produce a working application in a fraction of the time the old way takes me.

At my last job, an application took six months. Three if it was simple, up to a year if it was complex, and that six months carried the idea bouncing, research, design, development, QA, deploy and monitoring. This team does the same trip in weeks.

![Bar chart: weeks per application, 52 complex, 26 typical, 13 simple](/assets/img/posts/citizen-dev-delivery-weeks.png)

<small>Source: my own delivery record at my previous job.</small>

What the comic does not show is who moved into the execution row. They are [citizen developers](https://www.mendix.com/glossary/citizen-developer/): business users with little to no coding experience, a term Gartner coined, who build applications with whatever tool they can reach. No development training, no application security training, and code that solves their own problem and holds up in a real production environment. Not perfect code. Working code. That difference is where my job lives now.

The upside is not the speed. It is the handoff that disappeared. Old model: the person with the problem explains it to someone with a different context, waits months, and hopes the delivery covers the parts of the problem that never made it into the ticket. When the person who has the problem also does the build, the context never gets lost, and the product fits the case.

![Bar chart: stages per request, seven in the old cycle, one with a single person](/assets/img/posts/citizen-dev-handoffs.png)

<small>Source: the same cycle, split by the stages my team used to hand off.</small>

## The part nobody wants to hear

Controlling this is another problem. Everyone walks around with things they want solved. When business, security or governance says no, the reaction is a kid told he cannot have candy. He knows it is bad for him. He knows it will cost him dinner. The wanting does not move, and the next step is the complaint, the tantrum, the negotiation, and then doing it behind a closed door.

A good parent talks and offers something else. Security should behave the same way, and most of the time we do not, which is where shadow AI comes from. Anyone who touched a phone in the last three years has used a model. A Google search answers before the first result. A profile picture came out in Ghibli style. A developer ran Claude or Codex on a real task.

Corporate settings make it sharper, because business expects acceleration and the ask becomes "use AI for everything". Most of us lived that story. Few lived it in order.

The product I see most often is a chatbot sitting on top of production data, reachable from the public internet, with no security testing, because the goal was to ship fast, bring revenue in and improve the UX. A no from security does not stop it. It moves it out of the inventory. Then an attack lands and nobody notices, because shadow AI does not show up in any dashboard until it has a customer.

The other end of that same week belongs to the security team. Thousands of attacks to triage, items to open, prioritize, close, delegate and confirm, not enough hours, and a request to go faster with the same silver bullet.

## Three walls

Adoption still hits three of them.

Compliance: the rules for your industry, the types of data, the geography where processing happens.

Process: new tools and new steps to learn, on top of a delivery schedule that already has no slack.

Permission: is this allowed, where does it run, which model, what does it cost, and how do we validate the output the way QA validates a release.

So we end up with a pile of problems everybody wants solved, and a dirt road full of potholes with a crowd pointing down it, nobody asking whether your car gets through.

## Roads, not walls

Security keeps getting framed as the department that says no. I would rather it be the one that builds roads.

That means fewer blind blocks, a pace the delivery team can work with, and tools pre-approved before anyone asks: validated against the regulations that apply and blessed by the business. The world will keep moving faster than any of us can catch up. A car going from A to B needs a road with controls on it — lanes, lights, a speed limit — that respects the other drivers and keeps the pedestrians alive. Permission is infrastructure, not paperwork.
