# Study Cycle

![version](https://img.shields.io/badge/version-1.0.0-blue) ![type](https://img.shields.io/badge/Claude-skill-orange) ![python](https://img.shields.io/badge/python-3.x-green)

A one-to-one AI study system for Claude. It teaches a topic or prepares you for an exam, tracks what you know between sessions, and tells you in hours whether your plan fits your calendar.

The skill ships as `study-cycle/` with the internal name `study-lms`.

## Quick start

```
git clone https://github.com/<your-username>/<your-repo>.git
```

1. Zip the `study-cycle/` folder, or download `study-cycle.zip` from the [latest release](../../releases/latest).
2. Add the zip as a skill in your Claude workspace.
3. Start a chat: "I have an exam in 5 days, here are my slides."

## What it does

- **Teaches** in micro-lessons of 200 words or less, each with one concrete example and a check question.
- **Tests** with seven quiz modes: diagnostic, cold, formative, summative, retrieval, verification and exam simulation.
- **Plans** a dependency-ordered roadmap with a Mermaid diagram, instead of following textbook order.
- **Checks your calendar** before it teaches anything. If the required hours exceed your available hours, it says so and recommends a feasible mode.
- **Writes essay exams** in a lecturer's style from your slides, with a rubric and a self-grading sheet.
- **Remembers** your progress in a `study-tracker.yaml` file that you save and bring to the next session.

## Two profiles

| | Mastery | Exam |
|---|---|---|
| Goal | Build a capability | Perform on a specific exam |
| Coverage | Prunes topics that do not serve the goal | Covers every unit in your uploaded material |
| Difficulty | Adapts to you | Fixed |
| Cuts | Allowed in the plan | Only with your approval |
| Ends with | Milestone gates | A full or short exam simulation |

Your knowledge map carries over when you switch from Mastery to Exam.

## The study cycle

| Stage | What happens | Reference file |
|---|---|---|
| 0. Intake and Fit Check | Pick a profile, set the deadline, ingest your material, run the fit check | `intake-and-fit-check.md` |
| 1. Probe | Diagnose what you already know | `quiz-engine.md` |
| 2. Plan | Build the roadmap, clusters and coverage ledger | `planning-and-roadmaps.md` |
| 3. Teach | Micro-lessons, formative checks, milestone gates, pace checks | `teaching-and-retrieval.md` |
| 4. Retrieve | A no-hint review block after every 5 checkpoints | `teaching-and-retrieval.md` |
| 5. Assess and Calibrate | Exam simulation or study-case paper, then compare to real scores | `quiz-engine.md`, `study-case-exams.md`, `calibration-and-state.md` |

Claude loads only the reference file for the stage you are in, which keeps the context small.

## Core rules

1. Mastery and Exam profiles stay separate.
2. Exam mode never drops syllabus material without your approval.
3. The fit check is binding. A plan that needs more hours than you have is withdrawn, not offered.
4. A unit counts as `solid` only after a correct answer. Self-reported familiarity counts as `shaky`.
5. A full exam simulation runs only after the units are taught or verified.
6. You rate your confidence from 1 to 5 before you see an answer.
7. A retrieval block runs after every 5 taught checkpoints. If actual time reaches 130% of planned time, the fit check runs again.
8. Pass thresholds (0.80 for quizzes, 0.75 for exam simulations) are labeled untested defaults. A simulation score is not presented as a predicted exam score until you log at least 5 real scores.

## Fit check example

You have a Calculus final in 2 days, 8 free hours and 100 lecture slides.

```
python3 scripts/fit_check.py exam --units 100 --checkpoints 100 --hours 8.0
```

| Mode | Hours needed |
|---|---|
| Normal, full depth | 23.0 |
| Compressed, best case | 2.2 |
| Compressed, expected | 10.6 |
| Compressed, upper estimate | 18.9 |

Full depth needs 23.0 h and the compressed upper estimate does not fit in 8.0 h, so the verdict is `cannot_fit`. The skill recommends a shallow pass: cold-quiz every cluster, teach the highest-ranked failures, and name the remaining units as gaps. You confirm before it continues.

## Study-case essay exams

Ask for a practice exam from your slides. The skill:

- parses a past paper into an exam style profile, or uses a default template
- builds a blueprint (for example: 4 questions, 120 minutes, 100 points, 18 of 18 units covered)
- draws each question from one of seven archetypes: `data_table_classification`, `compute_and_interpret`, `construct_artifact`, `explain_structures`, `scenario_analysis`, `error_finding`, `interpretation`
- randomizes the data for each question so a retake gives new numbers
- runs 10 pre-flight checks, including computing numeric answer keys from the final data, and ships the paper without the key
- grades your attempt against a rubric and routes weak areas back to teaching

Papers over material you have not studied are allowed on request and are labeled **Diagnostic Practice, Untaught Material**.

## Scripts

Both scripts need Python 3. `tracker_manager.py` reads YAML if PyYAML is installed, and JSON otherwise.

```
# Fit check for an exam
python3 scripts/fit_check.py exam --units 100 --checkpoints 100 --hours 8.0

# Pace check (planned vs actual minutes)
python3 scripts/fit_check.py pace --planned 90 --actual 120

# Study-case blueprint
python3 scripts/fit_check.py blueprint --units 22 --duration 120

# Tracker summary
python3 scripts/tracker_manager.py summary study-tracker.yaml

# Items due for spaced review
python3 scripts/tracker_manager.py next-retrieval study-tracker.yaml --today 2026-12-02

# Log a real exam score against its simulation
python3 scripts/tracker_manager.py log-real-score study-tracker.yaml --exam "UTS" --sim 78 --real 64 --date 2026-12-02
```

Review intervals are 1, 3, 7, 14 and 30 days.

## Using it

Start a session with any of these:

- "Teach me epsilon-delta proofs."
- "I have a Statistics exam in 5 days and 10 hours free. Slides attached."
- "Quiz me on chapter 4."
- "Make me a study case exam from these slides, 120 minutes, closed book."
- "Buatkan soal studi kasus UTS Statistika Dasar dari slide ini."
- "Here is my study-tracker.yaml. Let's continue."

At the end of each session the skill prints a session summary and an updated `study-tracker.yaml`. Save that file and upload it next time.

## Repository layout

```
study-cycle/
├── SKILL.md                         Orchestrator: rules, stage detection, routing
├── references/
│   ├── intake-and-fit-check.md      Stage 0
│   ├── planning-and-roadmaps.md     Stage 2
│   ├── teaching-and-retrieval.md    Stages 3 and 4
│   ├── quiz-engine.md               Quiz modes, Bloom quotas, JSON contract
│   ├── study-case-exams.md          Essay exam papers
│   └── calibration-and-state.md     Tracker, analytics, fallbacks
├── assets/
│   ├── output-templates.md          Fit check, quiz, retrieval, paper, summary formats
│   └── study-tracker-template.yaml  Persistent state template
└── scripts/
    ├── fit_check.py                 Fit check, pace, blueprint arithmetic
    └── tracker_manager.py           Tracker summary, review schedule, score log
```

## Languages

The skill works in English and Indonesian. Study-case papers match the language of your course and keep technical terms untranslated.

## Limits

- It teaches from your material and from Claude's knowledge. It does not replace your course's official syllabus.
- Pass thresholds are defaults and have not been validated against real exam outcomes.
- State lives in a file you manage. Without the file, the skill infers your stage from the conversation.
