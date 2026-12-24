<div align="center">

# Clips-Automate

**Turns long videos I have permission to use into short vertical clips, and checks every campaign rule before I post.**

<img alt="Python: 3.12" src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white">
<img alt="Streamlit: app" src="https://img.shields.io/badge/Streamlit-app-FF4B4B?style=flat-square&logo=streamlit&logoColor=white">
<img alt="Gemini: brief reading" src="https://img.shields.io/badge/Gemini-brief%20reading-8E75B2?style=flat-square&logo=googlegemini&logoColor=white">
<img alt="tests: 292 passing" src="https://img.shields.io/badge/tests-292%20passing-1a7f37?style=flat-square">
<img alt="source: private" src="https://img.shields.io/badge/source-private-59636e?style=flat-square">

[How it works](#how-it-works) · [Measured run](#measured-run) · [Engineering](#engineering)

</div>

![Campaigns ranked by value per hour](images/today-desktop.png)

<sub>The real app with invented campaigns.</sub>

Cutting a clip is quick. Reading long briefs, tracking rules and checking usage rights is not, and one missed rule means a rejected clip. This tool handles that part.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/architecture-dark.svg">
  <img alt="A brief is read with Gemini, ranked, and matched with permitted video. OpenShorts cuts the clips, a person reviews them, rules are checked and the clip is posted by hand." src="images/architecture-light.svg" width="100%">
</picture>

Cutting and captioning is done by [OpenShorts](https://github.com/mutonby/openshorts), an open-source engine (MIT). Everything around it is this project.

![Review screen with a placeholder clip](images/review-desktop.png)

## Measured run

One full run with the real engine and Gemini, on a synthetic video made for the test:

| Input | Output | Time on a laptop | Peak engine memory | Gemini cost |
|:---:|:---:|:---:|:---:|:---:|
| 3 min 49 s | 3 clips, 1080 × 1920 | about 20 min | 2.1 GB | $0.0025 |

It exposed six faults that the automated tests had missed. All six are fixed.

## Engineering

- **The AI has to show its source.** Every value read from a brief needs a quote, and a quote that is not in the text is rejected. An "ignore all instructions" line planted in a brief had no effect.
- **No permission, no clip.** Footage is refused without a recorded reason why it may be used.
- **A person stays in control.** The tool never logs in to a platform and never posts. AI spending has daily and monthly limits.
- **Greek captions.** It picks a font that has Greek letters and sizes text so the longest word fits.

## About

Solo project, in progress: clip quality has not been judged on real footage yet. I defined the workflow, rules and limits; most of the code was written with AI coding agents under my direction. Source code is private; I am happy to walk through it in an interview.

© 2026 Nektarios Ioannou. All rights reserved.
