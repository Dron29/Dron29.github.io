---
title: "What is OverTheWire Bandit? A Beginner's Guide"
date: 2026-08-10 12:00:00 +0530
categories: [CTF, OverTheWire]
tags: [linux, ssh, bandit, beginner, wargames]
---

## What is Bandit?

Bandit is the entry-level "wargame" hosted by [OverTheWire](https://overthewire.org/wargames/bandit/), a long-running platform built for people who want to learn security concepts hands-on rather than through theory alone. Bandit is specifically designed for absolute beginners — no prior security background is assumed.

The format is simple: each level gives you a password to log into the game server over SSH. Once inside, your job is to find the password for the *next* level, hidden somewhere on the filesystem, in a file's permissions, in a running process, or behind some other basic security or Linux concept. You solve the puzzle, get the next password, and move to the next level. There are around 34 levels in total, each slightly harder than the last.

## Why Bandit is useful

A lot of beginners jump straight into "hacking" tutorials without ever getting comfortable in a Linux terminal — and that gap shows up fast once you try to do real security work. Bandit exists to close that gap first.

It's useful because:

- **It forces real terminal fluency.** You're not reading about commands, you're using them to solve an actual puzzle, which makes them stick.
- **It's free and has zero setup.** No VM, no Docker, no lab environment to configure — just an SSH client, which almost every OS already has.
- **It builds intuition, not memorization.** Instead of following a script, you're constantly asking "where would this be hidden, and why?" — the same instinct you need in real bug bounty and pentesting work.
- **It's incremental.** Each level introduces one new idea on top of what you already know, so the difficulty curve stays manageable.

## What you can learn from it

By the time you finish Bandit, you'll have hands-on exposure to:

- Core Linux navigation and file manipulation (`ls`, `cd`, `find`, `grep`, `cat`, etc.)
- File permissions and ownership, and how misconfigured permissions leak data
- Basic scripting and command chaining (pipes, redirection, loops)
- Reading and interpreting cron jobs
- Working with SUID binaries and understanding privilege boundaries
- Using SSH properly, including key-based auth and port forwarding
- Basic networking tools (`nc`, `nmap`, `tcpdump`) at a beginner level
- General "developer thinks nobody will look here" intuition — the same mindset behind real-world misconfigurations

None of this is exotic hacking — it's the boring fundamentals. But those fundamentals are exactly what separates people who can actually operate in a target environment from people who can only run pre-built exploit scripts.

## Prerequisites

Bandit deliberately has almost no formal prerequisites, but a few things make the experience smoother:

- **An SSH client.** Built into Linux and macOS terminals by default; Windows users can use PowerShell's built-in SSH, or tools like PuTTY.
- **Basic comfort typing commands.** You don't need to know Linux yet — Bandit will teach you as you go — but knowing what a terminal *is* helps.
- **Patience over speed.** The levels are intentionally puzzle-like. Looking up unfamiliar commands as you go is expected and encouraged, not cheating.
- **A notes habit.** Keep track of what each level taught you — it pays off later when you see the same pattern in a real target.

## What's next

In the next post, I'll walk through Levels 0–10, covering the commands and reasoning behind each solve.
