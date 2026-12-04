---
title: "The Ideas Guy and the Execution Guy Are One Person"
date: 2030-01-01 00:00:00 -0600
permalink: /posts/ideas-guy-execution-guy/
categories: [AI, Security]
tags: [ai-lab, security, vibe-coding, governance, opinion]
draft: true
description: "A comic says AI gave us more builders and fewer buyers. The ideas guy and the execution guy are the same person now, and security is still answering with no."
---

> **TL;DR**
>
> - A comic keeps going around LinkedIn: three rows of stick figures — ideas, execution, usage. After AI the idea row explodes and usage shrinks to a handful.
> - The row that broke is the line between the ideas guy and the execution guy. They are the same person now, in a team with no development background.
> - That person is a citizen developer: no app security training, code running in production, and a security team that can only answer yes, no, or not yet.

I kept crossing the same comic on LinkedIn: two panels, three rows of stick figures.

![Comic: before and after AI, the idea row explodes and usage shrinks to four figures](/assets/img/posts/ai-idea-explosion-rishi-agarwal.jpg)

<small>"AI Idea Explosion: Fewer Consumers, More Ideas", published by <a href="https://www.linkedin.com/posts/rishi3195_ai-futureofwork-share-7491276282039705600-G88T/">Rishi Agarwal on LinkedIn</a>. Every copy I found runs without the artist's name.</small>

Before AI: a few people with ideas, more executing them, a crowd consuming the result. After AI: the idea row fills the panel, execution stays the same, and usage is four stick figures and white space. Everybody produces, almost nobody is left to buy.

I agree with the reading and think it names the wrong change. The row that broke is the line between the person with the idea and the person who executes it. They are the same person today, and the arrangement is becoming the normal way teams build, not a hack somebody got away with.

## The supply side

Appfigures counted 557,000 new apps and games in the App Store in 2025, 24% more than 2024 and the biggest release year since 2016. Demand did not follow: global in-app spending rose 10%, and the bottom quartile of subscription apps lost a third of its monthly revenue.

![Diverging bar chart: new App Store releases +24%, global in-app spend +10%, bottom-quartile app revenue -33%](/assets/img/posts/store-supply-vs-payout-2025.png)

<small>Sources: <a href="https://appfigures.com/resources/insights/20251205">Appfigures</a> (new App Store releases, 2025), <a href="https://sensortower.com/press/press-release-boosted-by-gen-ai-services-consumers-spent-more-money-in-apps-than-games-for-first-time">Sensor Tower, State of Mobile 2026</a> (in-app purchases), and <a href="https://www.revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026">RevenueCat, State of Subscription Apps 2026</a> (115,000 apps, quarterly MRR change).</small>

## The numbers on my side

My current project has people from different domains in the same room. None of them has shipped software for a living. Every one of them can produce a working application in a fraction of the old time.

At my last job an application took six months, three if it was simple and up to a year if it was complex. Those months carried the idea bouncing, research, design, development, QA, deploy and monitoring. Then the AI boom landed, the company started selling itself as AI-first and shipping at lightning speed, and the same six-month build now lands in weeks. Same products, shorter calendar.

What the comic skips is who moved into the execution row. They are [citizen developers](https://www.mendix.com/glossary/citizen-developer/), a term Gartner coined for business users with little or no coding experience who build applications with whatever tool they can reach. No development training, no application security training, and code that solves their own problem and holds up in production. Not perfect code. Working code. That difference is where my job lives now.

The upside is not the speed. It is the handoff that disappeared. The person with the problem used to explain it to someone with a different context, wait months, and hope the delivery covered what never made it into the ticket. When the same person does the build, the context survives.

## The part nobody says

Controlling this is another problem. Everyone walks around with things they want solved. When business, security or governance says no, the reaction is a kid told he cannot have candy. He knows it is bad for him. He knows it will cost him dinner. The wanting does not move, and the next step is the complaint, the tantrum, the negotiation, and then doing it behind a closed door.

A good parent talks and offers something else. Security should behave the same way, and most of the time we do not, which is where shadow AI comes from. Anyone who touched a phone in the last three years has used a model. A Google search answers before the first result. A profile picture came out in Ghibli style. A developer ran Claude or Codex on a real task.

Inside a company it gets sharper, because business expects acceleration and the ask becomes "use AI for everything". The product I see most often is a chatbot on top of production data, reachable from the public internet, with no security testing, because the goal was to ship fast and improve the UX. A no from security does not stop it. It moves it out of the inventory. Netskope counts [47% of generative AI users on personal accounts](https://threatlabs.netskope.com/reports/2026/cloud-and-threat-report-2026) and an average of 223 incidents a month per organization of sensitive data reaching AI apps. That is what an invisible inventory looks like in the logs.

The other end of that week is the security team. Thousands of attacks to triage, items to open, prioritize, close, delegate and confirm, not enough hours, and a request to go faster with the same silver bullet.

## Three walls

Adoption hits three, and there is data behind each one.

**Compliance.** [ISACA's 2025 survey](https://securitymattersmagazine.com/ai-use-outpacing-policy-and-governance-finds-isaca-survey) of European IT and security staff found 74% of employees already using generative AI at work, against 31% of organizations with a formal, comprehensive policy. So the honest answer to "is this allowed" is often "nobody wrote it down". What gets weighed when someone does: the type of data, the country where it is processed, and the rules of the industry.

**Process.** [Writer's 2026 survey](https://writer.com/blog/enterprise-ai-adoption-2026/) of 1,200 employees and 1,200 executives puts 79% of organizations reporting trouble adopting AI, and 75% of executives describing their own AI strategy as "more for show" than guidance. A process that lives on a slide is not a path.

**Permission.** The same executives were asked about unapproved tools: 67% believe their company has already suffered a breach because of one. That is the expensive wall. The work happens, the inventory does not.

So we have a pile of problems everybody wants solved and a dirt road full of potholes with a crowd pointing down it, nobody asking whether your car gets through.

## Roads, not walls

Security keeps getting framed as the department that says no. I would rather it be the one that builds roads.

That means fewer blind blocks, a pace the delivery team can work with, and tools pre-approved before anyone asks: validated against the regulations and blessed by the business. The world keeps moving faster than anyone can catch up. A car from A to B needs a road with controls — lanes, lights, a speed limit — that respects other drivers and keeps pedestrians alive. Permission is infrastructure, not paperwork.
