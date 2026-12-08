---
layout: post
title: "SmartLab: Building a Centralized Computer Lab Management & NFC System"
date: 2026-12-02
tags: [smartlab, flask, arduino, nfc, projects]
---

One of my biggest projects is **SmartLab**, a centralized computer laboratory management and administration platform built for schools, training labs, and classrooms . You can check out the repository at [github.com/thetechguy-kt/smartlab](https://github.com/thetechguy-kt/smartlab).

Instead of juggling separate tools for student sessions, teacher controls, storage quotas, and lab monitoring, SmartLab connects everything over a local client-server network—and pairs software with physical **Arduino + NFC** authentication.

### How It Works

SmartLab centers around a main server handling authentication, MySQL records, storage quotas, administration, and live monitoring across connected student, teacher, and admin machines:

- **Student Authentication:** Students log in via the SmartLab client using their GR number and password, verified against MySQL and tied to the lab PC they are using.
- **Teacher & NFC Authentication:** Teachers can sign in through the authentication flow or tap an authorized NFC card on a **PN532** reader wired to an **Arduino UNO**, with status feedback shown on a **16×2 I2C LCD**.
- **Teacher Dashboard & Controls:** Authorized teachers see connected systems and login states, with controls to lock, freeze/unfreeze, restart, or shut down lab computers.
- **Live Time Monitoring (LTM):** Centralizes lab monitoring and optional session recordings organized by date, session, class, and student PC.
- **Private Student Storage & Quotas:** Gives each student dedicated network storage keyed by student/GR number with enforced quotas so nobody hogs shared disk space.
- **Administration:** Lets admins manage users and bulk-import student accounts via spreadsheets.

### Hardware & Tech Stack

- **Backend & Web:** Python, Flask, Flask-SocketIO, MySQL, HTML, CSS, and JavaScript.
- **Hardware & Embedded:** Arduino UNO, PN532 NFC module, NFC cards/tags, 16×2 I2C LCD, and Arduino C/C++ libraries.
- **Extra Tooling:** OpenCV/video-processing components where needed, plus Python networking and spreadsheet libraries.

### Why It Matters

Shared lab accounts and scattered files create friction and weak accountability . SmartLab ties sessions to real users, restricts teacher management actions with proper authentication and NFC access, keeps student files in quota-backed network spaces, and leaves room for future smart-classroom features like attendance and health monitoring.