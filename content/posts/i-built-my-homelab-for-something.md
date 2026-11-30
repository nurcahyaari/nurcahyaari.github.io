---
title: I built my homelab for something...
summary: I wanted to build a telemetry tool for my old Mitsubishi Galant. Instead, I ended up building a Kubernetes homelab in Indonesia, managed from Japan.
tags:
    - Homelab
    - Kubernetes
    - DevOps
    - Self Hosted
    - Infrastructure as Code
date: 2026-11-30T11:14:49.785011377Z
updated: 2026-11-30T13:34:43.289119663Z
---

## Background

Since joining my current company, I've seen engineers working in an interesting field: ADAS, aka Advanced Driver-Assistance Systems. I'm not part of that work, so honestly, I only know it from the outside.

I looked up ADAS on Wikipedia, and it turns out ADAS can do a lot of things, such as:

- **Alerts and warnings**: blind-spot monitoring, driver drowsiness detection, driver monitoring systems, and forward collision warning
- **Driving task assistance**: adaptive cruise control, anti-lock braking systems, and automatic parking
- **Visual and environmental monitoring**: automotive head-up displays and navigation systems

And many more. If I listed all of them here, this article would become an explanation of ADAS rather than my story.

I believe the people working on it are super smart, because they write software for hardware, which is honestly beyond my knowledge. I've been working as a software engineer for over 7 years, but mostly on "backend" stuff.

Moreover, with all the AI hype, coding doesn't feel as fun as before. I remember my first job: I couldn't sleep until I had fixed a bug. Digging through Google, Stack Overflow, documentation, and Medium was my daily habit, and discovering a new tech stack was my whole life back then. That said, I agree that AI lets me learn and discover things more easily, and even faster.

So, why not create something I couldn't build before? Something beyond my own capability, something that even digging through Google wouldn't easily give me an answer to?

I also feel lonely and bored after relocating to another country, because I had to give up all my daily habits (I used to love driving my car or riding my motorcycle with no destination). So why not spend my time on something meaningful?

## My Car

<img src="/uploads/2026/11/1796043250160.jpg" alt="" width="505">Last year, around May 2025, I bought an 8th-gen Mitsubishi Galant because I'd loved this car since I was a kid. The real reason I bought it is a personal "thing" that I'd rather keep to myself. I didn't even need a car yet, since I prefer riding my motorcycle. It's more convenient.

The Galant is an old car, but it has an ECU. Every time I watch content about it, the creators always say something like, "The Galant is an old car, but it's sophisticated. You can't do regular maintenance with a non-Mitsubishi specialist, and a lot of Galant owners take their cars to mechanics who don't understand the Galant." They also say, "You can't guess what's wrong with a Galant. You have to scan it."

AI, loneliness, boredom, and my experience at my current company all sparked an idea. What if I built my own telemetry tool for my car, sent the data to my own server, and let machine learning classify what's wrong with it? That way, I could replace exactly what needs replacing, instead of having no idea what's wrong until the car suddenly stalls in the middle of nowhere.

I know about OBD, but I asked my AI agent about this idea first. I told it that my mechanic used an OBD scanner on my car. My AI agent told me that my car communicates through the MUT-II protocol instead of OBD, and that even though my mechanic used an OBD scanner, it was probably talking MUT-II. But I insisted it was OBD.

So I bought a cheap OBD scanner. Since I don't live near my car, I asked my brother, the most computer-savvy person I know, to try connecting it. And yeah, the scanner couldn't detect my car's ECU. My brother even thought my car didn't have an ECU lol. I asked my AI agent again, and yeah, the conclusion is that my car communicates through MUT-II.

Now I don't know which device can read it. The AI agent recommended a VAG 409.1 KKL cable with an FTDI FT232RL chip, but I'm not sure whether the sellers in Indonesia are legit, and the price is quite high. I feel like it's better to buy a vLinker FS, which costs more than the VAG cable but is a proper device. The problem is, I don't know whether it can read MUT-II or not. So I decided to postpone this project.

## From a Car Project to a Server

Then I started thinking: this project needs a server anyway. So what if I built my own personal server at home first, instead of focusing on the car telemetry tool? This idea gave me a new perspective:

- Setting up a server is good experience for me
- It'll be fun to set up a Kubernetes cluster myself
- I can use this homelab for my personal research

And there was one more reason: my old MacBook.

## My Old MacBook

<img src="/uploads/2026/11/1796043258225.jpg" alt="" width="402">My laptop is an Intel MacBook Pro from 2020. When I run several Docker containers, several VS Code windows, and several Chrome tabs, the fans spin like a jet engine about to take off. I rarely hit memory pressure, but the laptop is still sluggish.

So I started planning an upgrade. And of course, I wanted the top-tier spec: an M5 MacBook Air with 32GB of memory, because I wanted to:

- run several Docker images
- learn Kubernetes and set up a Kubernetes cluster
- run a local AI model

All of these are heavy workloads, and the bigger the workload, the more expensive the MacBook I'd need.

## Homelab

But the car telemetry project made me realize that what I actually need is a homelab. With a homelab, I can delegate all the heavy tasks to my server instead of my laptop, and keep my laptop light with fewer apps running locally. Even if I upgrade my old MacBook, I can save a hundred bucks by buying the base M5 MacBook Air instead.

And rather than just spending money on an M5 MacBook Air, I got another idea: what if I collect resource usage data from my current Intel MacBook on my homelab, and let machine learning tell me what spec I should buy, or even whether I should upgrade my Mac at all?

## Architecture

![](/uploads/2026/11/1796044767986.png)*Simplified view: networking, GitOps, and secrets. The CI/image pipeline is explained below.*

The diagram above shows the architecture of my homelab. Here's the tech stack I use:

- Proxmox Virtual Environment
- Kubernetes with kubeadm
- Tailscale
- AdGuard Home
- Prometheus
- Grafana
- Zot Registry
- GitHub Actions
- Infisical
- OpenTofu
- Ansible

That's a lot, right? Here's the reasoning behind each decision.

### Proxmox Virtual Environment & kubeadm

I use PVE because I want to manage several nodes in my cluster. Honestly, it'd be unwise to buy several machines just to get experience managing a multi-node cluster, especially since I don't know my resource consumption yet.

As for kubeadm, I read a lot of articles saying it's the hard way to start with Kubernetes, since you set up everything on your own. Because I want to learn how Kubernetes is actually set up, I chose it.

### Tailscale

My server is in Indonesia, and I'm in Japan. I don't want to open any ports on my home router, so I use Tailscale. My MacBook, my phone, and my brother's PC all join the same private network, and I can SSH into my server from anywhere as if I were at home.

### AdGuard Home

AdGuard Home is the DNS server for my devices, working together with Tailscale. Honestly, I didn't compare it with other options when I chose it.

### OpenTofu & Ansible

I use OpenTofu to create the VMs on Proxmox, so I can rebuild them anytime instead of clicking through the UI. I store the state in Cloudflare R2, because it's free for my usage and I don't want another paid subscription. Then Ansible installs Kubernetes on the VMs. Honestly, I'm still learning the OpenTofu and Ansible syntax, but that's the point of this homelab.

### Flux

At first, I wanted to use Argo CD because I see it a lot at work. But the worker node also runs my local AI model, and every bit of memory matters. Flux is lighter, so I chose it. Now I just push to GitHub, and Flux pulls the changes and applies them to my cluster.

### GitHub Actions & Zot Registry

Every time I push code, GitHub Actions builds the Docker image on GitHub's free runner, so my homelab doesn't spend any CPU on builds. The image is pushed to Zot, a container registry running inside my cluster. I chose Zot because it's light on memory and has a built-in web UI where I can see all my images. My images stay at home instead of on a public registry.

### Infisical

I don't want to put secrets in my Git repository. So I keep them in Infisical, and the External Secrets Operator pulls them into my cluster.

I also considered running Vault, but that means one more app on my cluster. I'd rather save those resources for my local AI model, so a hosted secret manager like Infisical fits better.

### Prometheus & Grafana

My monitoring lives on its own VM, outside the Kubernetes cluster. If the cluster breaks, I still want to see what happened. I installed Prometheus, Grafana, and node exporter directly as systemd services instead of using Docker, because Docker used too much memory on a small VM.

## My First App: The CMS Behind This Blog

The first real app I deployed on my homelab is the one you're using right now (well, indirectly). This blog runs on GitHub Pages, and I built my own CMS to manage its content.

The CMS itself runs on my homelab. It goes through the same pipeline as everything else: I push the code to GitHub, GitHub Actions builds the image and pushes it to Zot, and Flux deploys it to my cluster. When I write and publish an article, the CMS commits the content to my GitHub Pages repository, and GitHub Pages serves it to you.

So yes, this article was published from a server sitting in Indonesia, while I'm writing it from Japan.

## Local AI Today

Right now, I run Ollama and Open WebUI on my cluster. Since the ThinkCentre has no GPU, the model runs on the CPU. And honestly, it's super slow. Even if I just say "hey", it replies about 10 minutes later lol. That's when I realized a CPU-only mini PC isn't enough for local AI, which brings me to my next plan.

## What I Learned

- **Setting up Kubernetes was easier than I expected.** Following the docs, I could build the cluster without much trouble.
- **Networking and security are my weak points.** Things like CIDR were new to me, and I still don't fully understand them. That's what I want to learn next.
- **Remote hands matter.** Building a homelab from 5,000 km away only works because my brother was willing to help with the physical setup.

## What's Next

Later, I plan to build my AI machine. I'm going with an RTX 5060 Ti 16GB build, running bare-metal without Proxmox.

But I still like the idea of a small, always-on AI for simple questions. Since my ThinkCentre is already busy running the cluster, maybe I need another mini PC just to serve this "dumb" AI. If it doesn't know the answer, it won't make something up. Instead, it'll reply something like, "I'll ask my senior later." Then the question goes to the GPU machine (the "senior"), or to OpenRouter when even the senior doesn't know.

But I don't want the GPU machine running 24/7, because it eats a lot of power. So I want to set it up with Wake-on-LAN: it stays off, wakes up only when there's work to do, and shuts down again after.

I also want to install its OS with OpenTofu, even without Proxmox. Right now, OpenTofu only creates VMs on Proxmox. For the GPU machine, I want to go from bare metal to a ready Kubernetes node, all from code, without touching it manually. I'm still figuring out how to do that, and it'll probably be my next article.

Once I have a GPU, I also want to fine-tune models for specific use cases, like a "plant master" for my hydroponics project and a "coding master" to help me code.

Other plans:

- Take the CKA exam
- Add Home Assistant and monitor my house's electricity usage
- Collect my MacBook's resource usage and finally decide whether I should upgrade it

## Closing

I still can't read my Galant's ECU. But now I have a server waiting for that data. Maybe the next article will be about my car finally talking to my homelab.

## Source Code

Everything in this article is open source:

Manifests (Flux/GitOps):  <https://github.com/nurcahyaari-lab/nurcahyaari-lab-manifests>

Infra code (OpenTofu + Ansible): [https://github.com/nurcahyaari-lab/nurcahyaari-lab-infra](https://github.com/nurcahyaari-lab/nurcahyaari-lab-manifests)

CMS: [https://github.com/nurcahyaari-lab/github-cms](https://github.com/nurcahyaari-lab/nurcahyaari-lab-manifests)
