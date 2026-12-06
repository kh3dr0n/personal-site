---
title: My homelab
description: Two small machines running Proxmox, where I experiment and self-host a few services, and how I keep them up to date.
date: 2026-12-06
tags: [homelab, ai]
draft: false
---

I have a small homelab at home. It's where I try things I wouldn't try on my work laptop, and where a few services I use every day run locally.

```text
 .-------.    .-------.
 |  ( )  |    |  ( )  |
 |   .   |    |   .   |
 |   o   |    |   o   |
 |   o   |    |   o   |
 | +---+ |    | +---+ |
 | | 1 | |    | | 1 | |
 | +---+ |    | +---+ |
 | +---+ |    | +---+ |
 | | 2 | |    | | 2 | |
 | +---+ |    | +---+ |
 |+-----+|    |+-----+|
 ||LNV  ||    ||LNV  ||
 |+-----+|    |+-----+|
 |o o o o|    |o o o o|
 |o o o T|    |o o o T|
 |o o o C|    |o o o C|
 |o o o  |    |o o o  |
 '---+---'    '---+---'
     |            |
     +------+-----+
            |
            v
 .---------------------.
 | [o][o][o][o]   LAN  |
 '---------------------'
```

## The setup

Two small PCs, plugged into the same switch, run Proxmox, which takes care of the virtual machines and LXC containers. On top of that, Portainer manages two Docker nodes, so I can deploy most things from the browser.

Pi-hole handles DNS for the network and blocks ads. An Nginx reverse proxy gives each service its own domain name with HTTPS, so I type a name instead of an IP and a port.

Everything is connected with Tailscale. Wherever I am, my IPs and custom domain names work the same as they do at home.

## What runs on it

Mostly experiments, plus a few things I prefer to run locally. Some are Docker containers, some LXC containers and some VMs, depending on what fits:

- a k3s cluster with Argo CD
- VMs I start when I want to try something and delete afterwards
- Homer, a dashboard with links to everything else
- [Stremio Remote](/blog/stremio-remote/), the tool I built to open shows on the TV from my phone
- Ollama, to run LLMs locally
- Stirling-PDF, for editing PDFs without uploading them anywhere

Looking at that list, two machines, two Docker nodes and a Kubernetes cluster to run a dashboard, a PDF editor and a TV remote is probably overkill for my needs. My electricity bill would agree. Most days the hardest job the cluster has is keeping itself running, which I've decided counts as learning.

## Keeping it safe

Seeing where AI and security are heading, I didn't want updates to depend on me remembering them. So each machine runs a weekly update script, [homelab-update](https://github.com/kh3dr0n/homelab-update). It installs security updates on the host, takes a snapshot of each container before updating it so I can roll back, and pulls newer Docker images.

Every two weeks, a scheduled Claude task also does a full check of the setup. Both send their reports to Telegram, so I know what was updated, and what needs my attention, without logging in anywhere.
