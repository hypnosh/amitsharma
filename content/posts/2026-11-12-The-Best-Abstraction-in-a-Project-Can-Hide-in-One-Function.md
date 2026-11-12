---
date: '2026-11-12T12:57:30+05:30'
draft: false
title: 'The Best Abstraction in a Project Can Hide in One Function'
description: "A look at how a single betting function in a multiplayer poker app revealed a useful software design principle: model the underlying operation, not the visible user action."
tags:
 - Product Management
 - Software Architecture
 - Product Design
 - Backend Development
 - Abstraction
 - Engineering Decisions
 - Poker
 - Building Products
---

A few weeks ago, I went back to a project a friend and I had built around 2020. Poker-V was a browser-based multiplayer Texas Hold'em application. Players could create a private table, invite friends and play a game without having to install anything.

Going through the old code brought back a lot of memories, but one particular function caught my attention. It was called `Bet`, and it was intended to be the central point through which every betting action in the game would pass.

At first glance, betting in Texas Hold'em doesn't seem particularly complicated from an interface perspective. A player can check, call, raise, fold or go all-in. You could build five different operations to handle these actions, each with its own set of conditions and rules. But that would be modelling the interface rather than the underlying operation.

What all these actions have in common is that they change how much a player has committed to the current betting round. The difference lies in the amount they are committing and the circumstances in which they are allowed to do so.

That distinction led us towards a more interesting way of thinking about the problem.

## Model the underlying operation, not the visible action

The idea was to have one central function responsible for processing a player's contribution. The client would communicate the intended bet, while the backend would be responsible for interpreting it in the context of the current game state.

For example, checking means making no additional contribution when there is nothing to match. Calling means bringing your contribution up to the current amount required. Raising means committing more than that amount, while folding means withdrawing from the hand. Going all-in means committing whatever chips you have available.

These are five different actions from the player's perspective, but they all affect the same underlying state: the player's contribution to the betting round.

The backend therefore needs to know more than what button the player clicked. It needs to know how much that player has already committed on the current street, what the current bet is, whose turn it is, and how many chips the player has left. With that context, it can determine what the requested contribution represents and whether it is legal.

This was the direction we wanted to take with `Bet`: one authoritative place for the betting logic, rather than having clients make decisions independently and then asking the backend to reconcile them.

## A single entry point doesn't make the problem simple

The function in the repository is an unfinished implementation of that idea. It retrieves the existing bets, adds the new contribution, updates the player's bet and status, and has the outline of the subsequent operations: updating the pot, adjusting the player's stack, moving the action pointer and determining whether the betting round is complete.

The comments also reveal where we still had work to do, particularly around pot calculations and side pots. Those are not trivial details in poker. When players go all-in for different amounts, the pot has to be divided into layers, with different players eligible to win each layer. Getting that right requires careful accounting across the entire hand.

We hadn't completed all of this when the project stopped. The function was a work in progress, not a finished betting engine. But the architectural intention is still something I find useful.

A good abstraction doesn't eliminate complexity. It gives complexity a sensible place to live.

## The lesson beyond poker

I see this pattern in product and software design quite often. Interfaces tend to reflect the choices visible to users, and it is tempting to build the underlying system around those same choices. Sometimes that's appropriate. But often, several apparently different actions are just different ways of changing the same underlying state.

Finding that common operation can lead to a cleaner interface, less duplicated logic and clearer ownership of business rules. It can also make the system easier to extend, because a new user-facing action doesn't necessarily require a completely new backend operation.

Revisiting six-year-old code is an interesting exercise. There are plenty of things I'd approach differently today, and plenty of unfinished work. But occasionally, you come across a design decision that still makes sense.

For me, `Bet` was one of those decisions. Not because we had perfected the implementation, but because we had identified the right question to ask: what is the underlying operation we're really trying to model?