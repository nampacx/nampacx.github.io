---
author: Michael Kokonowskyj
pubDatetime: 2026-12-15T09:00:00Z
title: "Freehand experiment: a workout journal and a CI pipeline"
featured: true
draft: false
tags:
  - ai-agents
  - github-copilot
  - github-actions
  - azure
  - foundry
description: "After two small Freehand contributions I built a workout journal on Azure and wired Freehand into GitHub Actions: a label or @freehand mention ships features."
---

## TL;DR

- 🛠️ Over the weekend I contributed two things to [Freehand](https://github.com/microsoft/FreeHand): a GitHub Copilot bug fix in the desktop app ([#571](https://github.com/microsoft/FreeHand/pull/571)) and Entra CLI login instead of an API key for Foundry ([#577](https://github.com/microsoft/FreeHand/pull/577)).
- 🏋️ Then I used it for something I actually need: a [workout journal](https://github.com/nampacx/workout-jounral) that tracks exercises and reps, which the Google Health API doesn't give me.
- 🤖 Freehand now also runs in my CI/CD pipeline: set the `freehand` label on an issue or mention `@freehand` in a comment, and it gets to work. First feature delivered: a QR code to open the app on my phone.

## Contributing first, then using it

Over the weekend I did some tests with Freehand and ended up contributing two things:

- A GitHub Copilot bug fix in the desktop app: [microsoft/FreeHand#571](https://github.com/microsoft/FreeHand/pull/571)
- Entra CLI login instead of an API key for Foundry: [microsoft/FreeHand#577](https://github.com/microsoft/FreeHand/pull/577)

Both helped me a lot, so the obvious next step was: use it now.

## Building something that helps me

I didn't want to implement just anything. I wanted something that really helps me.

I currently track my workouts with the Google Health app. The app is great, and it also provides an API, which I used in the past for my [health dashboard](https://github.com/nampacx/NampacX-Health-Web-Dashboard). Sadly, that API doesn't give me the workout details like exercises and reps.

So, tl;dr, I found my app: the [workout-jounral](https://github.com/nampacx/workout-jounral).

### The setup

To be fair, I used Claude at the beginning to set up the repo. I didn't want to burn through the AI credits my company provides for GitHub Copilot, and I had already purged my Foundry resources anyway.

The architecture is simple, and Claude also came up with the plan to implement it. The important constraint was a solution on Azure that is as cheap as possible while still being highly secure.

Once the initial setup was done, I switched to Freehand.

## Freehand in the CI/CD pipeline

Something else I needed to check out was Freehand inside a CI/CD pipeline. The idea is simple:

1. A GitHub Action is triggered when I set the `freehand` label on an issue, or mention `@freehand` in an issue comment.
2. The pipeline starts and installs Freehand and all the other tools it needs.
3. Freehand uses a fine-grained personal access token (see [FREEHAND.md](https://github.com/nampacx/workout-jounral/blob/main/.github/FREEHAND.md) in the repo) and does its thing.

Since Entra ID auth was still missing (until my PR) and the Copilot integration was a bit bugged, I figured I'd have to implement that part as well. Turned out it just worked. 🎉

So now I have a more or less autonomous Freehand pipeline running.

### First test: a QR code

The first thing I tested was adding a QR code to the static web app, which I can scan on my phone to track workouts. Nothing special, but after a few minutes the pipeline had implemented the feature.

## One more thing: MAI Code 2

I've wanted to try the MAI Code 2 models for some weeks. I hoped to deploy them on Foundry, but that's not possible, so in the workout project I run Freehand with MAI Code 2 through my GitHub Copilot connection instead.

## Conclusion

It was cool to use Freehand, and I really like that it's open source. To be honest, I never really contributed to OSS or saw the necessity (blame on me). But it's pretty cool that I can now ask Freehand to analyze Freehand and come up with ideas for how I can use Freehand best. 🤯
