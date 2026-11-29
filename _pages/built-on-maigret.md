---
layout: page
title: Services built on Maigret
permalink: /built-on-maigret/
description: Open-source tools, hosted services, AI agents and Linux distributions that other people built on top of Maigret, the open-source username search engine.
nav: false
noindex: true
sitemap: false # noindex and a sitemap entry contradict each other
---

Maigret is MIT-licensed, so anyone can wrap it into whatever they need. Here is what people did with it.

## Open-source projects

- **Flowsint** - a platform for graph-based investigations; Maigret is one of its enrichers
- **secator** by freelabz - a pentester's swiss army knife; Maigret runs in its ready-made user hunt workflow
- **H4X-Tools** - a terminal toolkit for OSINT and recon
- **EmploLeaks** by Infobyte - finds members of a company with leaked credentials and uses Maigret to look up their profiles
- **InfoHound** by Fundació i2CAT - pulls data about a web domain and runs Maigret over the usernames it finds
- **Consensus-OSINT** - searches by name, email and phone, combining many open-source tools
- **Gokboru Intel** - OSINT by phone number and name, with Maigret as one of its providers
- **WhoCord** - Discord OSINT that checks the usernames it finds through Maigret
- **Trace** - a local investigation platform with Maigret in its tool catalog
- **Estorides** - aggregates and correlates OSINT sources

## Hosted services

- **Social Links** - an OSINT and social media investigation platform
- **Noimosiny** - an OSINT platform for investigators, analysts and security teams
- **FreeUsername** - a username search site and Android app with its own engine; its site list combines Maigret's database with data from WhatsMyName and Sherlock
- **WhatsMyName.io** - a username search site
- **UserSearch** - a username search service
- **Maigret on Apify** - runs a search in the cloud and hands back JSON or CSV; two separate implementations of it exist

## AI agents and integrations

- **mcp-maigret** by w0h1v - an independent MCP server, so an AI assistant can run Maigret on its own
- **osint-tools-mcp-server** - an MCP server bundling several OSINT tools
- **pentest-ai** - an AI pentester, plus a set of Claude Code subagents that install and call Maigret
- **Agentic-Bug-Hunter** - an AI bug bounty kit
- **hackingtool-plugin** - a Claude Code plugin on top of hackingtool
- **CTI Expert** - a cyber threat intelligence skill for Claude Code and Codex
- **Aether** - an AI agent for OSINT
- **bugbounty-lab101** - a bug bounty workbench with Maigret in its tool registry

## Toolkits and installers

- **hackingtool** - an all-in-one hacking toolkit
- **awesome-osint-arsenal** - installs a hundred-plus OSINT tools with one command
- **L0p4 Toolkit** - a security toolkit that ships Maigret inside
- **cybersec-toolkit** - an installer for hundreds of security tools

## Linux distributions and packages

- **nixpkgs** and **BlackArch** - both carry a Maigret package
- **Trace Labs OSINT VM** - a virtual machine for finding missing people, with Maigret preinstalled
- **Exegol** - Docker images for pentesting
- **OSINTk.o** - a Kali-based image for OSINT
- **Athena OS** - a cybersecurity distribution
- **Argos** - turns Ubuntu into an OSINT workstation
- **nix-security-box**, **RedNix** and **termuxvoid** - package sets for Nix and Termux

## Or run your own

The web interface ships inside the `soxoj/maigret:web` Docker image and comes up as a hosted app in one click.

Built something on Maigret? Tell me on Telegram, `@soxoj`, and it goes on this list.
