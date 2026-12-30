<a href="https://alvinsaju9-hub.github.io/"><img align="right" src="https://raw.githubusercontent.com/alvinsaju9-hub/alvinsaju9-hub.github.io/main/alvin-saju.png" width="96" alt="Alvin Saju monogram"></a>

# Hi, I’m Alvin Saju

[**Visit my portfolio ↗**](https://alvinsaju9-hub.github.io/)

I’m from Jaipur, India. I’m learning Python and AI, and I’m exploring other programming languages too. My main interest right now is application security.

I want my projects to be easy to try. I write down the steps, include a small example and add tests for things that can go wrong.

## [AutoRefactor AI](https://github.com/alvinsaju9-hub/AutoRefactor-AI)

[![Python checks](https://github.com/alvinsaju9-hub/AutoRefactor-AI/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/alvinsaju9-hub/AutoRefactor-AI/actions/workflows/checks.yml) · Python 3.12 · Streamlit · Groq

I used to run AI suggestions before reading them. Now I can paste two versions of a function and compare them without an API key. If I want a second opinion, I can ask Groq. The web app never runs either version.

One example I like is an average score with no scores to average. Returning zero avoids a crash, but does zero mean the same thing as “no results”? That’s the sort of question I want to catch before I keep a change.

[Try the three examples](https://alvinsaju9-hub.github.io/#autorefactor-demo) · [Run it locally](https://github.com/alvinsaju9-hub/AutoRefactor-AI#quick-start) · [Read the code](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/app.py) · [Why I separated testing](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/docs/security-design.md)

## [FileWatch Lite](https://github.com/alvinsaju9-hub/FileWatch-Lite)

Change “one” to “two” in a text file and the size stays the same. FileWatch Lite can still spot the edit because it compares file hashes. I built it with Python’s standard library, so you don’t need to install extra packages.

I found a case where FileWatch could say “No changes” after an edit. If a snapshot listed the same path twice, Python kept only the last hash. [Here’s how to reproduce the case](https://github.com/alvinsaju9-hub/FileWatch-Lite#duplicate-paths) and see why FileWatch now rejects that snapshot.

[Try the Windows demo](https://github.com/alvinsaju9-hub/FileWatch-Lite#try-it-on-windows) · [Read the tests](https://github.com/alvinsaju9-hub/FileWatch-Lite/blob/main/test_filewatch.py)

## [AS Game Guard Lite](https://alvinsaju9-hub.github.io/#gameguard)

A tiny, free Android helper for reducing accidental game exits using built-in phone settings. It includes a local PIN-protected control panel, Quick Settings shortcut and game launcher. No ads, internet permission, game modifications or root. Android 8.0+; closed source. The APK and PIN logic have been verified; device testing is pending.

[Download APK](https://alvinsaju9-hub.github.io/downloads/ASGameGuardLite-v1.0.0.apk) · [Setup and limitations](https://alvinsaju9-hub.github.io/#gameguard)

## Try these in your browser

- [FileWatch Lite demo](https://alvinsaju9-hub.github.io/#filewatch-demo) — Copy a sample file and see why it shows up as new.
- [Python review quiz](https://alvinsaju9-hub.github.io/#python-quiz) — Guess what six short Python examples do, then check the explanations.

These demos run in the browser without uploading files or running Python.

## What I’m working on

| Topic | What I’m learning |
| --- | --- |
| AI | How to spot a bug in a suggested fix and decide which code to share with an AI service |
| Python testing | [How to test a timeout without waiting for one](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/test_runner_policy.py) |
| File handling | [How to check file sizes, read UTF-8 text and clean up temporary files](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/test_runner_files.py) |
| Application security | [Why a timeout alone can’t protect your files](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/SECURITY.md) |

I’m also learning the basics of Linux and networking so I can understand how to protect the apps I build.
