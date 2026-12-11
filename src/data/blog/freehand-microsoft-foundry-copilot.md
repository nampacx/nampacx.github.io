---
author: Michael Kokonowskyj
pubDatetime: 2026-12-11T12:00:00Z
title: "Trying Microsoft Freehand with GitHub Copilot and Foundry"
featured: false
draft: false
tags:
  - foundry
  - ai-agents
  - github-copilot
  - azure
description: "Installing Freehand was easy, getting a key was the blocker. Anthropic failed, GitHub Copilot worked, and an agent-built Foundry setup got me running on a GPT model."
---

## TL;DR

- 🖐️ [Freehand](https://github.com/microsoft/FreeHand) installed in minutes by following the guide. The hard part was getting model access.
- ❌ Anthropic API: failed, no credits. ✅ GitHub Copilot subscription: worked right away.
- ☁️ I had Freehand itself set up a Microsoft Foundry model with `azd`, then connected Freehand to it. Watch the default throughput limit.

## Freehand or FreeHand?

Like many others, I heard about [Freehand](https://microsoft.github.io/FreeHand/) for the first time last week and was eager to try it. Fun fact: I'm still not sure whether it's *Freehand* or *FreeHand*. The [docs](https://microsoft.github.io/FreeHand/) and the [repo](https://github.com/microsoft/FreeHand) spell it differently. I'll go with Freehand, which is also how the app calls itself.

I planned to test it on Monday. That went about as well as you'd expect, so I finally tried it today, Friday. Nevertheless, following the guide, the installation was very simple.

## The blocker: keys

Then came the real blocker: a model to talk to, which means keys.

### Attempt 1: Anthropic

No problem, I thought, I'll just generate an Anthropic API key. Freehand accepted it and saved it, but the first request failed:

![Freehand with the Anthropic provider answering HTTP 400 because the credit balance is too low](../../assets/images/freehand/anthropic-credit-error.jpg)

_The key was fine. My credit balance was not._

### Attempt 2: GitHub Copilot

So I continued with GitHub Copilot, which worked great. Freehand uses the official Copilot SDK, so my existing subscription was all I needed:

![Freehand with the Copilot provider replying to hello](../../assets/images/freehand/copilot-hello.jpg)

## Attempt 3: Freehand meets Foundry

I also wanted to try something else: models hosted on Microsoft Foundry. Why not try Freehand there too?

So a new repo was born: [Freehand-meets-Foundry](https://github.com/nampacx/Freehand-meets-Foundry). Of course I wanted to put Freehand to work on it, so I pasted the link to the Freehand repo and asked Freehand to use `azd` to set up a Microsoft Foundry resource and a `gpt-6.1-terra` model deployment. It also wrote a connection document explaining how to wire Freehand to the deployment.

I followed those instructions and, voilà, Freehand now runs on a Foundry-hosted model:

![Freehand connected to a gpt-6.1-terra deployment on Microsoft Foundry via an Azure OpenAI key](../../assets/images/freehand/foundry-connected.jpg)

## One thing I missed

The throughput limit of the Foundry deployment defaulted to 10, which is not enough for an agent that fires several requests in a row. I had to raise the quota (tokens-per-minute capacity) on the deployment. After that, it worked.

## Conclusion

Overall, this was very easy to set up, thanks to the agents doing most of the work, including the infrastructure for their own backend. Now I can start running some tests and see how well Freehand performs.
