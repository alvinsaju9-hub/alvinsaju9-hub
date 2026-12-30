<a href="https://alvinsaju9-hub.github.io/"><img align="right" src="https://raw.githubusercontent.com/alvinsaju9-hub/alvinsaju9-hub.github.io/main/alvin-saju.png" width="96" alt="Alvin Saju monogram"></a>

# Hi, I’m Alvin Saju

[**Visit my portfolio ↗**](https://alvinsaju9-hub.github.io/)

I’m from Jaipur, India. I’m learning Python and AI, and I’m exploring other programming languages too. My main interest right now is application security.

I want my projects to be easy to try. I write down the steps, include a small example and add tests for things that can go wrong.

## [AutoRefactor AI](https://github.com/alvinsaju9-hub/AutoRefactor-AI)

[![Python checks](https://github.com/alvinsaju9-hub/AutoRefactor-AI/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/alvinsaju9-hub/AutoRefactor-AI/actions/workflows/checks.yml) · Python 3.12 · Streamlit · Groq

When I first built AutoRefactor, it ran each fix the AI suggested before I could read it. That made me rethink how the app worked. Now it shows me the changes line by line, and I can decide what to test.

Here’s one example from the score calculator.

```diff
- avg = sum(numbers) / len(numbers)
+ avg = sum(numbers) / len(numbers) if numbers else 0.0
```

This fixes the crash when the list is empty. The example still fails if the title is missing. I wrote about [what the fix missed and why I review suggestions first](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/docs/security-design.md).

[Explore the code](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/app.py) · [Read the security changes](https://github.com/alvinsaju9-hub/AutoRefactor-AI/commit/8949263f13ada8c9096bb50571d9d6a1d952ee17) · [Try the app locally](https://github.com/alvinsaju9-hub/AutoRefactor-AI#quick-start)

## [FileWatch Lite](https://github.com/alvinsaju9-hub/FileWatch-Lite)

Change “one” to “two” in a text file and the size stays the same. FileWatch Lite can still spot the edit because it compares file hashes. I built it with Python’s standard library, so you don’t need to install extra packages.

I found a case where FileWatch could say “No changes” after an edit. If a snapshot listed the same path twice, Python kept only the last hash. [Here’s how to reproduce the case](https://github.com/alvinsaju9-hub/FileWatch-Lite#duplicate-paths) and see why FileWatch now rejects that snapshot.

[Try the Windows demo](https://github.com/alvinsaju9-hub/FileWatch-Lite#try-it-on-windows) · [Read the tests](https://github.com/alvinsaju9-hub/FileWatch-Lite/blob/main/test_filewatch.py)

## Try these in your browser

- [FileWatch Lite demo](https://alvinsaju9-hub.github.io/#filewatch-demo) — Copy a sample file and see why it shows up as new.
- [Python review quiz](https://alvinsaju9-hub.github.io/#python-quiz) — Guess what six short Python examples do, then check the explanations.

Both demos run in the browser without uploading files or running Python.

## What I’m working on

| Topic | What I’m learning |
| --- | --- |
| AI | How to spot a bug in a suggested fix and decide which code to share with an AI service |
| Python testing | [How to test a timeout without waiting for one](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/test_runner_policy.py) |
| File handling | [How to check file sizes, read UTF-8 text and clean up temporary files](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/test_runner_files.py) |
| Application security | [Why a timeout alone can’t protect your files](https://github.com/alvinsaju9-hub/AutoRefactor-AI/blob/main/SECURITY.md) |

I’m also learning the basics of Linux and networking so I can understand how to protect the apps I build.
