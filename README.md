# Hi, I'm Alvin Saju 👋

I’m learning application security by building Python tools. One question behind my latest project is **how can you review an AI-generated fix without running it first?**

## [AutoRefactor AI](https://github.com/alvinsaju9-hub/AutoRefactor-AI)

A Streamlit app that shows suggested Python fixes as a line-by-line diff. You can inspect each change and download the suggestion as text.

The first version ran generated code automatically. I moved testing out of the web app so that reviewing a suggestion never triggers execution. The separate local runner is for trusted files only.

[See an example](https://github.com/alvinsaju9-hub/AutoRefactor-AI#example) · [Explore the security changes](https://github.com/alvinsaju9-hub/AutoRefactor-AI/commit/8949263f13ada8c9096bb50571d9d6a1d952ee17) · [View automated checks](https://github.com/alvinsaju9-hub/AutoRefactor-AI/actions/workflows/checks.yml)

## What I’m learning

- **Python testing** — checking timeout and error handling with mocks
- **Application security** — understanding what subprocess limits protect and where isolation is needed
- **Linux and networking** — building a foundation for defensive security

`Python 3.12` · `Streamlit` · `pytest` · `GitHub Actions` · `Groq API`
