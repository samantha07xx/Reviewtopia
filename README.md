# Reviewtopia

A study hub that turns your course files into an exam study map. Add a subject, upload your lecture notes and past papers, describe the exam, and Claude builds a study map for it.

It's a single HTML page built to run as a [claude.ai](https://claude.ai) Artifact. This repo is the empty starter version: no subjects or course content are included.

## Files

```
index.html   The Study Hub page
BUILD.md     What Claude does when you ask it to build a study map
```

## How it works

**You**
1. **Add a subject.** Give it a name and its icon appears.
2. **Upload your files.** Lecture notes, practice problems, and solutions if you have them (PDF, images, text, up to 20 MB each).
3. **Describe the exam.** Weighting, topics to skip, extra practice to include.
4. **Press Build** and paste the one-line request into your Claude project chat.

**Claude** reads every file and publishes a study map for the subject. The hub shows each subject's status (Add files, Ready to build, Waiting for Claude, Claude is building, Study map ready) and links to the map when it's done.

## What a study map includes

- Every practice question tagged to its lecture section
- Each question retyped with its key, or a Claude-written solution clearly labelled unofficial
- Mistakes in official keys flagged
- A practice plan (Must do, Similar, Skip) ordered by exam weighting
- Condensed notes for every section
- An Ask Claude chat per section and per question, saved
- Tick-off progress

## Running it

Publish `index.html` as a claude.ai Artifact with these capabilities:

| Capability | Used for |
|---|---|
| `db` | Storing subjects (collection `subjects`) |
| `assets` | File uploads |
| `user` | Knowing who is viewing, so only the owner can edit |

Opened as a plain local file the page will render, but saving and uploads need the Artifact runtime.

See [BUILD.md](BUILD.md) for the full build flow.
