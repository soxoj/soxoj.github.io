---
layout: page
title: Services built on Maigret
permalink: /built-on-maigret/
description: Open-source tools, hosted services, mobile apps, AI agents, Linux distributions and courses that other people built on top of Maigret, the open-source username search engine.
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
- **SkyFall** - a desktop OSINT investigation toolkit
- **KNWLDGBox** - a web platform for OSINT and media tools
- **Helix** - username OSINT that takes Maigret's hits as leads and re-checks every one live
- **Spotlight** - an OSINT investigation orchestrator for journalists
- **recon** - an OSINT aggregator that runs Maigret alongside other username tools
- **Wiwok** - an OSINT tool for username, email and phone investigations
- **InfoHunter** - an OSINT tool for security and threat intelligence work that runs Maigret for username analysis
- **OSINTel-Dashboard** - a Flask web interface for running OSINT tools from one place
- **Vesper** - a fast username OSINT engine in Go that works from Maigret's site database
- **Exposure-Check-OSINT** - a self-hosted checker of whether your email, username, phone or password is exposed

## Hosted services

- **Social Links** - an OSINT and social media investigation platform
- **Noimosiny** - an OSINT platform for investigators, analysts and security teams
- **FreeUsername** - a username search site and Android app with its own engine; its site list combines Maigret's database with data from WhatsMyName and Sherlock
- **WhatsMyName.io** - a username search site
- **UserSearch** - a username search service
- **FootprintIQ** - a digital footprint scan that shows what anyone can find about you and gives a cleanup plan
- **maigret-tool.online** - runs a Maigret username lookup in the browser with nothing to install
- **Maigret on Apify** - runs a search in the cloud and hands back JSON or CSV; three separate implementations of it exist

## Mobile apps

- **Maigret: OSINT Username Finder** - an iOS username search app that carries the Maigret name

## AI agents and integrations

- **mcp-maigret** by w0h1v - an independent MCP server, so an AI assistant can run Maigret on its own
- **osint-tools-mcp-server** - an MCP server bundling several OSINT tools
- **pentest-ai** - an AI pentester, plus a set of Claude Code subagents that install and call Maigret
- **Agentic-Bug-Hunter** - an AI bug bounty kit
- **hackingtool-plugin** - a Claude Code plugin on top of hackingtool
- **CTI Expert** - a cyber threat intelligence skill for Claude Code and Codex
- **Aether** - an AI agent for OSINT
- **bugbounty-lab101** - a bug bounty workbench with Maigret in its tool registry
- **investigators-copilot** - an open-source OSINT and investigation toolkit for Claude Code
- **CyberMind** - an AI-powered security CLI for Kali Linux
- **Kali GPT** - an AI assistant for Kali Linux that runs Maigret among its tools
- **sleuth** - a multi-phase investigation workflow for Claude with Maigret-based username enumeration
- **Spider** - a multi-agent system that turns Claude Code into an autonomous pentest red team

## Toolkits and installers

- **hackingtool** - an all-in-one hacking toolkit
- **awesome-osint-arsenal** - installs a hundred-plus OSINT tools with one command
- **L0p4 Toolkit** - a security toolkit that ships Maigret inside
- **cybersec-toolkit** - an installer for hundreds of security tools
- **setup_hack_env** - an automated installer for a pentesting environment
- **supercli** - one CLI to reach thousands of command-line tools
- **Kentra** - a Kubernetes offensive security framework that runs Maigret from its official Docker image

## Linux distributions and packages

- **nixpkgs** and **BlackArch** - both carry a Maigret package
- **Trace Labs OSINT VM** - a virtual machine for finding missing people, with Maigret preinstalled
- **Exegol** - Docker images for pentesting
- **OSINTk.o** - a Kali-based image for OSINT
- **Athena OS** - a cybersecurity distribution
- **Argos** - turns Ubuntu into an OSINT workstation
- **Pwnbox** - a NixOS pentesting environment
- **PenNix** - a reproducible NixOS-based pentesting container
- **nix-security-box**, **RedNix** and **termuxvoid** - package sets for Nix and Termux

## Courses that teach Maigret

- **OSINT Username Tools** by The OSINTion - a one-hour course on Holehe, Maigret, Sherlock and WhatsMyName
- **What Is OSINT: Open Source Intelligence Course Part 1** by StationX - with a bonus lesson on user searches with Maigret
- **Maigret: Sherlock With a Bigger Rolodex** by OSINT 101 - a beginner module on broader username searches
- **OSINT: технология боевой разведки** by Codeby Academy - a Russian-language OSINT course
- **OSINT (киберразведка)** by INSECA - a Russian-language practical OSINT course with Maigret in its toolset

Built something on Maigret? Tell me on Telegram, `@soxoj`, and it goes on this list.
