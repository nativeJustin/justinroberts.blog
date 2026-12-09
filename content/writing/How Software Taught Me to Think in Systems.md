---
title: "How Software Taught Me to Think in Systems"
tags:
  - work
date: 2026-12-09
---

I think one of the things I'm most grateful for about working in software is how it's changed the way I think about the world.

I didn't take a particularly traditional path into software. I graduated high school and went straight into the workforce. I worked at a company that manufactured asphalt sealer before eventually getting into valet, where I worked my way up to becoming a portfolio manager responsible for a handful of hotel accounts.

Then COVID happened, I got laid off, and I taught myself how to program.

I've always considered myself an intellectually curious person. I never went to college because I didn't really know what I wanted to do, and I wasn't particularly interested in paying a bunch of money to figure that out.

One of the things I struggled with in school was that I'd often be given a piece of the puzzle without ever being shown what the bigger picture looked like. It was difficult for me to understand why something mattered without understanding what it was a part of.

Programming was different. I could build something, change it, break it, and figure out how to fix it. I've come to realize that I don't really understand something until I get my hands on it and play around with it.

When I first started working in software support, my understanding of things was still pretty narrow. I knew what an API was and what it did, but I didn't necessarily think much about what happened after I made an API call. I knew that X did Y, and that was good enough for me at the time.

I think that started to change when I worked at a company that built a mobile walkie-talkie app.

We had these devices called radio gateways that allowed us to connect traditional two-way radio systems to our software using Radio over IP (RoIP).

When I first started working with these things, I essentially locked myself in a room with one and went through every single setting on the device. I'd change a setting, test it, and see what happened. I'd play around with jitter buffer settings and packet sizes, transmit from my phone to the radio, and then from the radio back to my phone.

But understanding the device itself was only part of the problem. To get one of these things working from the ground up, I needed to understand networking, firewalls, TCP, UDP, encryption, and how the device communicated with our servers.

We also had enterprise customers running their own instances of our software. I found myself deploying virtual machine images, expanding disks, SSHing into servers, and trying to understand the architecture of the software running on them.

I wanted to understand how our web console interacted with the database, what our supernodes were responsible for, and how services communicated with one another using pub/sub.

What I found particularly interesting about the radio gateway was that the device itself was a system. It was comprised of hardware and software, each with their own individual components, and that entire system was just one small piece of a much larger system.

The further I went down that rabbit hole, the more curious I became about the things outside of our own software.

I could pick up a traditional two-way radio, speak into it, and have somebody on the other side of the world hear me on their cell phone.

That's pretty wild when you actually think about it.

A receiving radio picks up my transmission, and the gateway turns that audio into digital packets. Those packets travel across a network, potentially through dozens of hops on the internet, to a server that could be sitting in a data center in India or Ukraine. If the phone is on a cellular connection, that information eventually makes its way to a cell tower, where it's transmitted through the air to somebody's phone. Their phone receives it, decrypts it if necessary, decodes it, and plays the audio back through a speaker.

And all of that can happen in a fraction of a second.

I still think about this when I drive past a cell tower. I've always wondered what the world would look like if we could see all the information being transmitted wirelessly around us. Imagine if we could assign different colors to those transmissions and actually see them moving between devices.

There's so much happening around us at any given moment that we're completely oblivious to.

Over the years, I've gotten into the habit of developing mental models of pretty much anything I'm trying to understand. Sometimes I'll use Obsidian to map out what a system looks like, what its individual components are, and how they interact with one another.

I don't necessarily need to understand every component in great detail right away. Having a mental model of the greater system gives me some context for what I'm learning and allows me to know where to look when I want to understand something more deeply.

This is particularly helpful when debugging software. If I understand the architecture of the system, I can start narrowing down where a problem might exist without necessarily knowing the intricacies of every service within it.

It's also changed the way I approach solving problems more generally.

As a Deployment Strategist, a lot of what I do involves trying to understand whether the problem somebody is describing to me is actually the problem we need to solve. Oftentimes, it's just a symptom of something happening further upstream.

I find myself asking a lot more questions before jumping into a solution. What's happening upstream of this? What's happening downstream? If I make a change here, how does that affect everything else? Are other people experiencing this same problem for the same underlying reason?

One of my favorite books on this subject is *The Goal* by Eliyahu Goldratt, which introduced me to the theory of constraints.

Once you understand what a system looks like and what it's trying to accomplish, you can start to identify what's actually constraining it. What's limiting how much the system can get done? And if you alleviate that constraint, what becomes the next thing holding the system back?

I think we see a lot of this in the world of AI right now. People are finding ways to make individual parts of a process significantly faster without necessarily understanding what that means for the rest of the process.

If you're using AI to produce something twice as fast, but the people responsible for reviewing that work were already struggling to keep up, what have you actually accomplished? You might have just doubled the amount of work waiting for review.

The same thing applies to something like strength training. You can spend all the time in the world trying to optimize your training program, but if you're not eating enough or getting adequate sleep, you might be spending a lot of time optimizing something that isn't really your constraint.

Interestingly enough, the more I've come to understand complex systems, the more I've come to value simplicity.

Introducing complexity introduces debt. In software, that might be another service that needs to be maintained. In a business process, it might be another step somebody has to remember to do. Every additional piece is something that needs to be understood, managed, and accounted for.

I think it's worth spending time understanding the system before deciding what to add to it. Sometimes the best thing you can do is figure out what you can strip away.

This way of thinking has even influenced the direction of my career. A business is a system, too, and reading *The Goal* got me thinking a lot more about how the work I was doing contributed to the business.

I've written before about how I think everybody at a software company is in sales to some degree. Everybody should understand how the work they're doing contributes to the company generating revenue. Part of the reason I moved into sales was that I wanted to see more directly how the company earned that revenue.

What's funny about all of this is that none of these systems are new to me. The internet existed long before I knew how it worked. The businesses I worked at before getting into software were systems. The human body I've spent my entire life living in is a system.

I just didn't look at things that way.

I don't think software necessarily made me a more intellectual person, but I do think it gave me a framework for understanding things that I didn't have before.

Software taught me to recognize the systems that were always there. And I think the world has become a much more interesting place to me because of it.
