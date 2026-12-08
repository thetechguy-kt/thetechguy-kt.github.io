---
layout: post
title: "Interview Queue Caller System: Real-Time Queues for Multi-Room Interviews"
date: 2026-12-08
tags: [projects, python, flask, windows, networking]
---

Whenever walk-in interviews or multi-room hiring drives run at scale—whether for a school hiring teachers or a large organization recruiting across sectors—things get chaotic fast. Waiting candidates lose track of turns, receptionists field constant status questions, and interviewers coordinate manually. I built the **Interview Queue Caller System** ([github.com/thetechguy-kt/interview-caller-system](https://github.com/thetechguy-kt/interview-caller-system))—released under the MIT License—to keep candidate queues organized across a local network.

### Why I Built It Around Four Coordinated Apps

Instead of cramming everything into one cluttered screen, the system splits responsibilities into four dedicated apps connected over a shared folder and local network:

- **Candidate POS Application:** Runs on the Reception PC to check candidates in and kick off the queue. One critical rule: it must start first before any other app opens so state stays clean.
- **Interview Control Panel:** Runs on each Interview Room PC so interviewers can call the next candidate smoothly from their room.
- **Central Display Application:** Runs on a TV or large monitor extended from the Reception PC (or a dedicated display machine) to broadcast live token numbers alongside their assigned room numbers.
- **Record Viewer Application:** Streams candidate data from an Excel sheet over Flask (introduced and maintained in Releases 2 and 3) so HR and staff can monitor reporting counts in real time.

### Flexible Network Topologies (Type A vs. Type B)

I designed the deployment around real-world office and school networks using a gateway/switch, mapped network drives (`Re-Connect at sign-in`), and either Python/Anaconda (Python 3.11 target, 3.9+ minimum) or pre-built `.exe` binaries:

- **Type A (Dedicated Server Share — Recommended):** Uses a dedicated server (such as Windows Server 2012 R2 Standard) hosting the shared folder and Record Viewer server for the Reception PC, Interview Room PCs, and optional HR PC.
- **Type B (Reception PC Share):** Lets the Reception PC itself host the shared folder and Record Viewer server when you don't have a standalone server machine.

### Practical Requirements & Customization

- **Hardware Baseline:** Built to run on accessible hardware—an Intel Core i3 (6th Gen) or AMD FX-6300 at 1.7 GHz+, at least 4 GB RAM (8 GB recommended), and 128 GB+ storage (especially on the Reception PC or Server for large candidate pools), with network connectivity and internet access in place and verified via `ping`.
- **Open & Modifiable:** Because it is licensed under the MIT License, teams can adapt the code, re-package builds with PyInstaller, and tailor it to their own hiring flow.

Full manual and source files are over at [github.com/thetechguy-kt/interview-caller-system](https://github.com/thetechguy-kt/interview-caller-system).