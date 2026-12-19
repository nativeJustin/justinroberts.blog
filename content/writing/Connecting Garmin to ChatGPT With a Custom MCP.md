---
title: "Connecting Garmin to ChatGPT With a Custom MCP"
tags:
  - ai
date: 2026-12-19
description: "How I built a custom MCP server to connect Garmin Connect to ChatGPT, with separate connections for my wife and me, in about an hour."
---

I've been wanting to build an integration between Garmin Connect and ChatGPT for probably a year now.

I wear my Garmin every day. I track my workouts, sleep, heart rate, HRV, and a bunch of other metrics that I'd love to be able to analyze with the AI tools I already use.

The problem has always been getting access to my data.

Garmin has had APIs for other businesses to integrate with, but getting official API access to your own data as an individual hasn't been nearly as straightforward.

I've always assumed Garmin would rather have me use their own tools to analyze that data, especially now that they're building out their own AI offerings. I don't know if that's actually why, but it's been a little frustrating.

Every so often I'll go back and check whether anything has changed.

This morning I was lying in bed and started thinking about it again. I figured I'd take another look.

Turns out Garmin has a [Personal API](https://developer.garmin.com/gc-developer-program/personal/personal-faq/).

Apparently, they [rolled this out in October of this year](https://garminrumors.com/garmin-connect-developer-program-personal-starter-enterprise/), so I only missed it by a couple of months. You can now log into Garmin Connect, generate your own API key, and programmatically access your health and fitness data.

Well, now I had something to do this morning.

## Building a custom MCP

When I'm working in Claude Code, I'll oftentimes set up environment variables with API keys and have Claude interact with APIs directly.

I could've done the same thing with Garmin, but I wanted to be able to pull that data into ChatGPT from my phone just as easily as I could from my computer.

A remote MCP server made the most sense for what I was trying to do.

For anybody unfamiliar with MCP (Model Context Protocol), it's a standard that allows AI applications to discover and interact with external tools.

Garmin had already documented the endpoints I needed. I just needed to expose them as tools, figure out authentication, and deploy the server somewhere ChatGPT could access it.

I worked with ChatGPT to build the server in TypeScript, put the code in a GitHub repository, and deployed it to Cloudflare Workers.

The architecture looks something like this:

```text
ChatGPT (custom MCP plugin)
        |
        | HTTPS + OAuth
        v
Cloudflare Worker (TypeScript MCP server)
        |
        | Garmin access token
        v
Garmin Connect (Personal API)
```

I used GitHub OAuth to authenticate access to the server and stored my Garmin API key as an encrypted secret in Cloudflare.

Most of the troubleshooting ended up being related to OAuth. We ran into some issues with browser redirects, exchanging tokens with GitHub, and eventually how the Cloudflare Worker was making requests to Garmin.

Nothing particularly crazy, but there were a few things we had to work through before I could actually use it.

## What can I do with it?

The MCP server has 13 read-only tools that give ChatGPT access to things like:

- Activities and workout details
- Sleep
- Heart rate and heart rate zones
- HRV
- Body Battery
- Stress
- VO2 max
- Body composition
- Daily steps

I also built a tool that pulls together several of those metrics into a weekly summary.

I can now open ChatGPT on my phone and ask it something like:

> How has my sleep and recovery been over the last seven days?

And it can actually go out and retrieve that data from Garmin.

My wife also wears a Garmin, and since we share a ChatGPT account, I figured I might as well set one up for her too.

I didn't need to build another MCP server from scratch. I was able to use the same codebase and deploy a second instance with its own credentials and authentication configuration.

We now have two separate Garmin plugins in ChatGPT that we can reference depending on whose data we want to look at.

## This took about an hour

I don't think the most interesting part of this project is necessarily what I built.

It's how long it took me to build it.

A few years ago, this would've been one of those side projects I worked on over a couple of weekends.

And realistically, I probably wouldn't have done it. As much as I wanted access to my Garmin data, I don't think I would've wanted it badly enough to spend several weekends building an integration.

But in about an hour this morning, I went from finally getting access to Garmin's API to having two independently deployed MCP servers, OAuth authentication, 18 passing automated tests, and a working integration that both my wife and I can use.

I think what excites me most about AI is how many of these little ideas that I otherwise wouldn't have pursued are now worth exploring.

It's kind of funny when you think about it. The part of this project that took the longest was waiting on Garmin.

What a cool time to be working in tech.

If you're interested in setting this up for yourself, I've made the code and deployment instructions available on [GitHub](https://github.com/nativeJustin/garmin-connect-mcp).
