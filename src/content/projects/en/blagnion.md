---
title: Blagnion
tagline: The Android app that brings IUT Blagnac grades, timetable and email together.
kind: Side project
year: "2026"
tags: [Kotlin, Jetpack Compose, Android, Cloudflare Workers, GitHub Actions]
order: 2
featured: true
links:
  demo: "https://scodocprime-web.florian-taesch-wolffer-gaming.workers.dev"
  github: "https://github.com/Flopignolesque/Blagnion"
---

## Context

During the degree, information is scattered: grades on ScoDoc, the timetable on flopEDT, courses on Iris, email on the university webmail. I wanted everything in one app, signed in with the university credentials.

## What I did

- **Android app** in Kotlin with Jetpack Compose: overall and per-unit averages, rank, assessment details, absences, timetable, email and Iris.
- **Notifications** as soon as a new grade is posted, with periodic checks and quiet hours at night.
- **Grade simulator** matching ScoDoc's calculation.
- **Installable web version** (for iPhone), running through Cloudflare Workers.
- **Automatic APK build** on every push with GitHub Actions.

## Security

- On Android, no middleman server: the app talks directly to the university services.
- Password encrypted with **AES-GCM** using an **Android Keystore** key that never leaves the phone's hardware.
- Cloud backup disabled, **HTTPS only**, sandboxed web pages, optional biometric lock.
- Open source, with no key or password in the repository.

## What I learned

Handling other people's credentials means thinking about every place they travel through and are stored, and writing down the risks that remain.
