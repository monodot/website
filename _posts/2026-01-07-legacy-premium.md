---
date: 2026-01-07 12:00:00 +0000
title: "The legacy premium"
description: "The modernisation-deferral tax: you modernise the platform but not the apps, and end up paying premiums on both sides."
tags:
  - modernisation
  - cloud-native
syndicated:
  linkedin: https://www.linkedin.com/posts/tomint_theres-a-hidden-tax-that-some-teams-dont-activity-7413981361348243456-1Cpa
---

I've noticed this pattern lately: teams modernise their platform, but not the apps themselves, and they end up paying a premium on both sides.

## The half-modernisation trap

A platform team has decided to adopt modern cloud technologies, and they decide on containers. They move to ECS, and they build a lovely set of CI/CD pipelines. Great.

But then, they stop! They modernise the platform, but not the apps.

One team I worked with recently runs apps in beautiful ECS containers, but on decade-old runtimes. Everything is modern, except the apps themselves.

At first I thought - that's a bit unusual! But it's not, it's everywhere once you look deeper.

Modernising apps is, quite franky, terrifying. It comes with risky code changes, rewrites, expensive consulting fees, and a lot of testing. And even then, you don't know if there's some underlying subtle change in a library that fundamentally changes how your app works.

It's probably easier to just not touch the precious things at all. 

Also: the last person to touch an old app tends to be stuck with it, and nobody likes being that person.

## The double premium

But postponing modernisation **does** cost money; it's just that teams don't really see where the money goes.

If you don't modernise, what does the money get spent on?

- Extended Life Support fees for ancient runtimes
- Expensive SaaS services which have support for your ancient runtimes
- Custom instrumentation work (modern observability tools assume you're using a recent framework)
- Engineers patching and workarounding, instead of building useful stuff
- The opportunity cost of missing out on tooling or services that would make your engineers' life easier
- Costs of hiring specialist engineers who understand your legacy stack

So you actually end up paying a **legacy premium**, on BOTH sides:

- A premium for your lovely, managed, infinitely-scalable but expensive cloud infrastructure 
- A premium for the tools and people that can still handle your old runtimes

The legacy premium hides very well in budgets. When financial year end comes, you'll be paying for it somewhere, but you won't know exactly where. It will probably all just roll under the budget of "keeping the show on the road".

I don't think that teams that do this are making the wrong call. Everything is a trade-off. Sometimes you've got to weigh up the cost of modernisation against the stability of your current setup, especially if you've got paying customers who depend on your fragile, ancient system.

But you've got to be honest about the price you're paying for it if you don't modernise. It's a real $/£ amount; it just doesn't show up in the summary that gets presented to the CTO after you finish moving everything to ECS.
