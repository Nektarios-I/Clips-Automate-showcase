# Clips-Automate

A local tool that takes a long video I have permission to use, helps turn it into short vertical clips, and checks each one against the campaign's rules before I post it by hand.

![Review screen with a clip and its rules](images/review-desktop.png)

*The real app with demo data. The campaign is invented, and the video is a placeholder generated for the demo, not a clip made by the tool.*

## The problem

Making short clips for a campaign is mostly admin: reading long briefs, tracking rules and deadlines, checking usage rights, and working out whether it was worth the time. Missing one rule can mean a rejected clip.

## My role

Solo project. I defined the workflow, the rules and the limits, and I make every publishing decision. Most of the code was written with AI coding agents working under my direction.

**What is not mine:** the video cutting and captioning is done by [OpenShorts](https://github.com/mutonby/openshorts), an open-source engine under the MIT licence. My project is everything around it: campaign ranking, brief reading, permission checks, review, rule checks, post kits, reminders and reporting.

## Main features

- Reads a campaign brief with Gemini and shows the exact words behind each field
- Ranks campaigns by estimated value per hour of work
- Refuses footage without a recorded reason why it may be used
- Human review: approve, reject, trim or change the opening text
- Checks captions, length and disclosure against the campaign's rules
- Daily and monthly spending limits for AI calls
- Never logs in to a platform and never posts by itself

## From video to finished clip

```mermaid
flowchart LR
  A[Campaign brief] --> B[Read with Gemini<br/>quotes checked]
  B --> C[Ranked list]
  C --> D[Permitted video]
  D --> E[OpenShorts engine<br/>third party]
  E --> F[My review]
  F --> G[Rule checks]
  G --> H[Post kit]
  H --> I[I post by hand]
  I --> J[Reminder and results]
```

*High-level diagram.*

![Campaign list, demo data](images/today-desktop.png)

<p>
  <img src="images/today-mobile.png" alt="Campaign list on a phone, demo data" width="260">
  <img src="images/review-mobile.png" alt="Review screen on a phone, demo data" width="260">
</p>

## Tech stack

Python 3.12, Streamlit, SQLite, Pydantic, Typer, Gemini API, Docker, pytest, mypy, Ruff.

## Hard problems

**Trusting an AI to read a brief.** A wrong pay rate or a missed rule costs real work. Every value must come with a quote, and a quote that is not in the text is rejected. I confirm each field. In a test, a planted "ignore all instructions" line inside a brief was ignored.

**Greek text in video.** The first real run drew Greek opening text as empty boxes, and captions ran off the screen. The tool now picks a font that has Greek letters and sizes captions so the longest word fits.

## Testing and results

292 automated tests pass. I also ran the full chain once with the real engine and Gemini, on synthetic videos made for the test. Nothing was published.

| Measured in that run | Result |
|---|---|
| Input | 3 min 49 s of English speech |
| Output | 3 vertical clips, 1080 × 1920, with captions |
| Processing time on my laptop | about 20 minutes |
| Peak memory of the engine | 2.1 GB |
| Gemini cost reported by the engine | $0.0025 |

The run exposed six faults that the tests had missed. All six were fixed.

## Limitations and next steps

- Clip quality has not been judged on real footage yet.
- Reminders have not been tested with a real Telegram bot.
- Processing is slow without a graphics card.
- Next: a full run on a real video that I have permission to use.

## Source code

The source code is private. I can walk through it in an interview.

© 2026 Nektarios Ioannou. All rights reserved.
