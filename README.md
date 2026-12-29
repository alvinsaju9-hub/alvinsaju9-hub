<a href="https://alvinsaju9-hub.github.io/"><img align="right" src="https://raw.githubusercontent.com/alvinsaju9-hub/alvinsaju9-hub.github.io/main/alvin-saju.png" width="96" alt="Alvin Saju monogram"></a>

# Alvin Saju

[**Visit my portfolio ↗**](https://alvinsaju9-hub.github.io/)

I’m based in Jaipur, India, and I’m learning Python and artificial intelligence (AI) while exploring other programming languages. I’m especially interested in how developers can review AI-generated code before running it.

I’ll give every project my best. For me, that means testing edge cases, writing documentation people can follow and using feedback to improve my work.

## [AutoRefactor AI](https://github.com/alvinsaju9-hub/AutoRefactor-AI)

[![Python checks](https://github.com/alvinsaju9-hub/AutoRefactor-AI/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/alvinsaju9-hub/AutoRefactor-AI/actions/workflows/checks.yml) · Python 3.12 · Streamlit · Groq

The first version ran suggested fixes automatically. I separated the preview from the test runner so a developer can inspect a patch without executing it.

**A small example** from the app’s score calculator

```diff
- avg = sum(numbers) / len(numbers)
+ avg = sum(numbers) / len(numbers) if numbers else 0.0
```

This handles an empty list. What happens if the score has no title? The [case study](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/docs/security-design.md) walks through that question and the limits of automated checks.

[Explore the code](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/app.py) · [Read the security changes](https://github.com/alvinsaju9-hub/AutoRefactor-AI/commit/8949263f13ada8c9096bb50571d9d6a1d952ee17) · [Try the app locally](https://github.com/alvinsaju9-hub/AutoRefactor-AI#quick-start)

## [FileWatch Lite](https://github.com/alvinsaju9-hub/FileWatch-Lite)

A lightweight Python tool that compares folder snapshots. It finds added, changed and missing files, even when an edit leaves the file size unchanged. It runs locally with no extra packages.

[Try the Windows demo](https://github.com/alvinsaju9-hub/FileWatch-Lite#try-it-on-windows) · [Read the tests](https://github.com/alvinsaju9-hub/FileWatch-Lite/blob/main/test_filewatch.py)

## Try it in your browser

- [FileWatch Lite demo](https://alvinsaju9-hub.github.io/#filewatch-demo) — Toggle sample edits and see why copying a file creates a new path even when its contents match.
- [Python review quiz](https://alvinsaju9-hub.github.io/#python-quiz) — Predict six outcomes, check each explanation and review missed answers before retrying.

Both demos run in the browser without uploading files or running Python.

## What I’m practicing

| Area | Example from my work |
| --- | --- |
| AI | Reviewing model suggestions for edge cases and deciding what to share with an AI service |
| Python testing | [Simulating timeouts and failures without running submitted code](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/test_runner_policy.py) |
| File handling | [Testing UTF-8 input, byte limits and cleanup](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/test_runner_files.py) |
| Application security | [Documenting what a local process can still access](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/SECURITY.md) |

I’m also learning Linux and networking fundamentals for defensive security.
