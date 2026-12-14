---
date: '2026-12-14T09:39:01+05:30'
draft: false
title: 'Would You Drive a Car Made of 3D-Printed Nuts and Bolts?'
description: "Vibe coding makes software creation easier, but working prototypes aren't necessarily production-ready products. Why engineering discipline still matters."
tags:
 - Vibe Coding
 - AI Development
 - Software Engineering
 - Product Management
 - Product Leadership
 - Startups
 - Technical Debt
---

Imagine someone offering you a car assembled entirely from 3D-printed nuts, bolts, brackets and other mechanical components.

Every part has been printed to specification. The nuts fit the bolts. The brackets hold together. The engine starts. The wheels turn. The car even completes a test drive around the block.

Would you drive it to Pune?

You might reasonably ask a few questions first. What material was used? How much load can the components withstand? How do they behave under repeated stress? What happens when temperatures change? Has the assembly been tested beyond a short demonstration?

The fact that the car moves is encouraging. It isn't quite the same as knowing that it is safe to drive.

This is increasingly the distinction we need to make when talking about vibe-coded software.

## The illusion of a working product

AI coding tools have dramatically reduced the effort required to turn an idea into something tangible. Describe a workflow, provide a prompt, and you can have a working application surprisingly quickly. Add a few more prompts, and you might have authentication, a database, an admin panel and a reasonably polished interface.

For a founder, this is understandably exciting. For a product manager, it opens up possibilities that were previously constrained by engineering bandwidth. For a developer, it can be a substantial productivity multiplier.

But there's a subtle problem emerging in how we evaluate the output.

We are beginning to confuse functional completeness with engineering completeness.

A feature works. The workflow completes. The database stores the information. The dashboard displays the numbers. The demo goes well.

And we conclude that we have a product.

Except that a product isn't simply a collection of features that work independently. It is a system of interconnected components that must continue to work together under conditions that are rarely as predictable as a demo.

## The nuts and bolts matter

Consider what happens when you assemble a mechanical system.

A component might perform perfectly in isolation but fail when subjected to sustained load. A connection might hold during initial testing but loosen with repeated use. Two individually sound components might behave unpredictably when combined.

Engineering is partly about understanding these interactions and designing for conditions beyond the ones you initially expect.

Software is no different.

A function can return the correct result while introducing a performance problem elsewhere. An authentication flow can work perfectly while leaving an unintended access path open. A database operation can succeed while creating inconsistencies when two users trigger it simultaneously.

These aren't necessarily visible during a demonstration. Some won't even appear during routine usage.

They emerge at scale, under concurrency, during failures, when dependencies become unavailable, or when someone does something the original developer never anticipated.

This is where architecture, testing, security, observability and maintainability stop being technical niceties and become product requirements.

## The problem isn't vibe coding

I don't think the answer is to reject AI-generated code or insist that every line must be written by a human developer.

That would be missing the point.

AI-assisted development can be an excellent way to explore an idea, validate a workflow, test a hypothesis or build an early prototype. It can also be perfectly appropriate for production software, provided the necessary engineering discipline accompanies it.

The distinction is not between code written by humans and code written by AI.

It is between code that has been generated and a system that has been engineered.

A good developer using AI can move considerably faster without abandoning architectural judgment. A non-technical founder can build an impressive prototype without necessarily having the expertise to evaluate whether its underlying structure is suitable for production.

Both can produce something that works. Only one of those activities necessarily includes the work required to establish that it will continue to work.

## The product manager's responsibility

This has an interesting implication for product leadership.

When the cost of producing software falls, the temptation is to increase the volume of software being produced. More features, more experiments, more workflows, more integrations.

But the cost of building something is only one part of its lifecycle cost.

Someone still has to understand what happens when it breaks. Someone has to maintain it, secure it, monitor it and make changes without inadvertently breaking something else.

And someone has to decide which shortcuts are acceptable and which ones are simply deferred liabilities.

That last responsibility cannot be outsourced to an AI coding assistant.

Product leaders don't need to become architects or review every line of code. But they do need to ensure that engineering quality is part of the definition of done, rather than something that gets attention after the product starts attracting customers.

The questions we ask during development need to evolve accordingly.

Not just: Does it work?

But also: Under what conditions does it work? What happens when it doesn't? Can we identify the failure? Can we recover from it? And can we change this without rebuilding half the application?

## A prototype is allowed to be fragile

There's nothing wrong with building something held together by temporary solutions. Prototypes exist precisely to help us learn without committing to the cost of building a durable system.

The mistake is not building something fragile.

The mistake is forgetting that it is fragile.

A prototype that validates a customer need has done its job. It has reduced uncertainty about the product opportunity. It hasn't necessarily reduced uncertainty about the engineering required to deliver that product reliably.

We need to be equally comfortable saying, "This is good enough to learn from" and "This is not yet good enough to depend on."

The democratisation of software creation is a genuinely exciting development. But it doesn't democratise the consequences of poor engineering.

You can now build a car without knowing how to manufacture every nut and bolt. That doesn't mean you should stop asking whether those nuts and bolts can hold the car together.

**The easier it becomes to build software, the more important it becomes to know what we've actually built.**
