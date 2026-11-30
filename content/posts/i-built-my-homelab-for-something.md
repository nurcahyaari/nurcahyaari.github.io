---
title: I built my homelab for something...
draft: true
date: 2026-11-30T11:14:49.785011377Z
---

Currently, I am currently working at the company that has a dedicated team to do the research on an interesting project. "ADAS" aka Advanced Driver-Assistance Systems. I don't really understand what that team does, what their daily tasks are, or their objective, or their technology that they use. But what I think I know is that they are one of the users of my team's products. 

I looked through Wikipedia and searched for ADAS, and there are several things that ADAS could do

**Alert and Warning**

- Blindspot monitoring
- Driver Drowsiness Detection
- Driver Monitoring System
- Forward Collision Warning

**Driving task assistance**

- Adaptive cruise control 
- Anti-lock braking system
- Automatic parking

**Visual and environmental monitoring**

- Automotive head-up display 
- Automotive navigation system

\
And many more. If I put all of them here, this article will be the explanation of ADAS itself rather than about my story.

I believe that someone who works for that team is super smart, because they're actually writing software for hardware, which is honestly beyond my knowledge. I've been working as a software engineer for over 7 years but mostly doing "backend" stuff.

Moreover, due to the hype of AI, I think coding is not as fun as before. I remember when I was working for the first time at my first company, I couldn't sleep before I fixed the bug; diving into Google, Stack Overflow, documentation, and Medium was my daily habit. Discovering a new tech stack was my previous life. But I agree that I can learn and discover something more easily and even faster.

So, why don't I create something that I couldn't create before, something that is not possible to do with my own capability, something that even diving into Google also won't give you an answer to easily?

I also feel lonely and bored after relocating to another country. Because I get rid of all of my daily habits (I like driving my car or riding my motorcycle without any destination). So why don't I spend my time carefully?

Last year, around May 2025, I bought an 8th gen Mitsubishi Galant because I had liked this car since I was a kid. And the reason I bought this car is a personal "thing" that I don’t want to tell. I don't need a car yet, because I like riding my motorcycle rather than driving in a car. It's more convenient.

Mitsubishi Galant is an old car, but it has an ECU. Every time I watch content about the Mitsubishi Galant, the creator always says, "Galant is an old car, but it's sophisticated, so if you have a Galant, you can't do regular maintenance with a non-Mitsubishi specialist. A lot of Galant users take their Galant to mechanics who don't understand Galant", and the creator also says, "You can't guess the problem in a Mitsubishi Galant; you have to scan it"

**My Car**

AI, Loneliness, Boredom, and the experience of working at my current company triggered my mind. What if I build my own telemetry tool for my car, passing the data to my server, and let my machine learning classify the problem of my car? So I can replace what should be replaced instead of not knowing what's wrong with my car and suddenly it stalls nowhere.

I know about OBD, but I asked my AI agent first about this idea. I gave the information to AI that my own mechanic used an OBD scanner to scan my car. But I got information from my AI agent that my car communicated through MUT-II protocols instead of OBD. Even though my mechanic used an OBD scanner, it probably communicated through MUT-II protocols. But I insisted that it is the OBD protocol.

So I bought a cheap OBD scanner. Because I don't live next to my car, and the diligent person that I know about computers is my brother. So I asked him to try connecting that OBD scanner to my car. And yeah, the scanner couldn't detect my car's ECU. Even my brother thought that my car doesn't have an ECU lol. I asked my AI agent again, and yeah, my summary is that my car communicates through MUT-II. Now I don't know what device can read it. Because I'm not sure whether the sellers in Indonesia that sell the scanner are legitimate or not, and besides that, the device that is recommended by the AI agent is VAG 409.1 KKL with an FTDI FT232RL chip. But the price is quite high, and I feel like it's better to buy vLinker FS, which is more expensive than VAG but proper, but I don't know whether they can read the MUT-II protocol or not. So I'd rather postpone this project. 

I was pondering: because this project requires a server, what if I build my own personal server at home? Instead of focusing on making the telemetry tools for my car. And this idea gives me a new perspective.

1. I think setting up a server is good for my experience
2. It'll be fun to set up a Kubernetes cluster myself 
3. I can use this homelab for my personal research
4. I realize that I also want to upgrade my current Intel MacBook Pro 2020

**My old MacBook**

When I run several Docker containers, several windows of VSCode, and several tabs of Google Chrome. The fans spin like jet engines want to take off. Even though I rarely hit memory pressure. But this Laptop is sluggish. And I really want to upgrade to an M5 MacBook Air with 32GB of memory. The reasons are

1. running several Docker images
2. learning about Kubernetes and setting up a Kubernetes cluster
3. running a local AI model

**Homelab**

But, yeah, the previous project to collect telemetry from my car makes me realize. I think I need a homelab. And if I have a homelab, I can delegate all of the heavy tasks to my server instead of to my Laptop. With a slimming  application. Even if I upgrade my old MacBook, actually I can save a hundred bucks by buying a base model M5 MacBook Air instead.
