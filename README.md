# How a reel is made

## Problem

Many guides to AI video promise views or a one-click tool. This one shows the work: what the AI does, what a person decides, and what gets checked before anything is posted.

## What it does

It describes how the *Shapes of Mind* reels are made. An AI assistant writes a web page, the page draws every frame from a clock, a renderer turns it into an MP4, checks test the file, and a person approves it. There are seven steps, an example prompt and a list of checks to copy.

## How it was checked

The licence notes were researched on 14 November 2026 and not confirmed against every original page. Each one says what is still open.

## Limits

- You read and direct code; it is not a "no-code" method.
- It promises nothing about views, income, time or cost.
- The checks prove that a file is technically right. They don't prove that the video is good.
- The author's own check scripts are not included.

**Tools named in this guide** (plain-text mentions only; no affiliation or endorsement is implied): Claude Code (Anthropic), HyperFrames (HeyGen), GSAP, FFmpeg, ElevenLabs. Paid parts in the author's setup: a Claude plan for the assistant and an ElevenLabs plan for the AI voice and sound effects. Free parts: HyperFrames (Apache-2.0 per its repository), GSAP, FFmpeg. Check each licence on its own page before you rely on it; see "Check before you publish" at the end.

## The steps

1. **One idea, one sentence.** Write what the viewer should leave with. If it needs "and", it is two reels.
2. **Script: one voice, one idea.** About 70 to 85 words for a 35-second reel, one idea per line, a question first. Lock the script before generating any audio, because every re-take costs credits.
3. **The page.** Ask the assistant for one HTML file that draws every frame from time: a function `frame(t)` with no wall clocks and no random numbers (use a seeded hash), driven by a paused timeline that the renderer can seek. "Deterministic and seekable" is the rule that makes a render repeatable.
4. **Voice and sound.** Voice from an AI voice service, sound effects and a quiet bed from an AI sound-effects service, a room tone made in code. Level the voice first, then place everything under it.
5. **Checks (the gates).** See the list below. Run every one; never say a check passed without running it.
6. **Label.** A small "AI" badge on screen, a caption line naming the voice and sound tools, and the platform's own AI label switched on.
7. **Render, then approve.** Render the final file, run the gates on that file, watch it on a phone, and only then say yes or no. Nothing is posted without a yes.

## A minimal example prompt

```text
Make one HyperFrames project: a 1080x1920, 30 fps, 12-second canvas reel.
Put all drawing in a pure function frame(t) driven by a paused GSAP timeline.
No Date.now, no requestAnimationFrame, no Math.random (use a seeded hash).
One shape morphs from a circle to a square to a triangle; one bold title per shape.
Keep all text inside x 120-960 and y 300-1240. Then run lint and check, and
show me three snapshots before rendering.
```

Change the idea and the shapes; keep the rules. Read what comes back before you trust it.

## The checklist of gates

Write or ask the assistant to write a small script for each. The author's own scripts are not part of this guide.

- The project's lint and strict check pass.
- Snapshots at several timestamps, looked at by a person.
- **Safe zone:** all text inside the area the platform leaves free.
- **No text on text** at any frame (a script that steps the page frame by frame and compares text boxes).
- **No flashing:** a flash and pattern-flicker test on the final file.
- **Voice over bed:** the voice stays clearly louder than the bed and effects while it speaks (the author uses at least 15 LU of separation).
- **Final file:** size, frame rate, duration, 48 kHz audio, about -14 LUFS, peak under -1 dBFS, no silence gaps, sound at time zero, loop seam.
- A delivery render and a quality check on the exact upload file, a mono fold-down, a phone listen.
- These gates prove technical conformity, not quality or reach.

## What never to publish

- `.env` files, API keys, tokens, cookie files, account IDs, analytics exports, personal paths and email addresses. Rotate any key that was ever committed or shared.
- Raw AI voice or sound-effect files as separate downloads. Check your plan's terms: sound-effect output may only be allowed when mixed into a finished work. Ship only code-made audio in public examples.
- Stock files, generated images or footage from other services, other creators' videos or analysis, fonts without a redistribution licence, and renders you have not approved.
- Publish from a fresh clean copy, scan the whole history for secrets first, and read every file before it goes out.

## Names and credits

Write "made with Claude Code" and "HyperFrames" in plain text. Do not use logos, or wording that suggests Anthropic, HeyGen or ElevenLabs built, endorse or partner with your work. Say plainly that the voice and sound are AI-made.

## Check before you publish

These points were researched on 2026-11-14 from secondary and partial sources and were **not** confirmed against every primary page. Verify each one yourself; this is not legal advice.

- **HyperFrames:** Apache-2.0 per its repository. If you copy its files, keep the licence and notices. Catalog-block licences were not checked.
- **GSAP:** free including commercial use; redistribution of a bundled copy is not clearly addressed. Safer: have readers `npm install` it.
- **ElevenLabs:** commercial use needs a paid plan; sound-effect output is described as usable only combined with other material; the EU terms and Community Sharing setting were not read.
- **Anthropic:** a plain-text mention is allowed; no logos or implied endorsement; whether sharing prompts and skills is restricted was not confirmed against the Usage Policy.
- **Platform AI-label rules** (Instagram "AI info", YouTube altered or synthetic content, TikTok AI-generated): re-check on the day you post. In the EU, deployer transparency duties for AI-generated media (AI Act Art. 50) apply from 2 August 2026.

## Licence

This guide is licensed under [CC BY 4.0](LICENSE). Tool names and trademarks belong to their owners.
