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

## How a campaign is ranked

The first screen answers one question: which campaign deserves the next hour? The score is the expected income per hour of work, after everything that usually goes wrong:

| It considers | Because |
|---|---|
| Pay rate, minimum views and payment cap | A high rate means little if most clips never reach the minimum |
| Chance of approval | Rejected clips earn nothing |
| How fast the budget is being used | The money can run out before a clip is paid |
| Number of other creators | More competition for the same budget |
| Facts missing from the brief | Unknown is treated as a risk, never as "no rule" |

Campaigns for gambling, trading, crypto, adult or political content are blocked, as are those without permitted footage. The starting values are assumptions, and my own results replace them step by step. The score ranks; I choose.

## A normal day

1. **Scan.** Read new campaigns from one public list whose terms allow it, or paste a brief.
2. **Confirm.** Check the rules the AI found, each next to the sentence it came from.
3. **Cut.** Send permitted footage to the engine and collect the finished clips.
4. **Review.** Accept or reject each clip, and add the advertising label with one click.
5. **Check and post.** The caption is tested against the confirmed rules, then I post by hand.
6. **Learn.** Results are recorded and improve the next ranking.

Everything runs on one laptop with a local database and a daily backup.

## About

Solo project, in progress. In a first test on a real talk, I judged at least 3 of 6 clips good enough to use. I defined the workflow, rules and limits; most of the code was written with AI coding agents under my direction. Source code is private; I am happy to walk through it in an interview.

© 2026 Nektarios Ioannou. All rights reserved.
