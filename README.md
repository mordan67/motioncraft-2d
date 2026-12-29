# MotionCraft 2D

**A production skill for character-led, physically coherent 2D short-form animation.**

MotionCraft 2D helps a coding agent turn an idea into a timed, editable animation plan and, where a renderer is available, a finished clip. It combines visual storytelling, voice-led editing, whole-body performance, object continuity and evidence-based quality control. The aim is to make characters *act*, not simply move their mouths or slide across the screen.

## What makes the workflow useful

- A visual question in the opening, with a cause and payoff the viewer can follow.
- A voice-first timeline that preserves real performance rather than forcing dialogue into an arbitrary frame count.
- Contact-aware walking: planted feet, center-of-mass shifts, step arcs, and upper-body follow-through.
- Explicit ownership and hand contacts for props, with cut-to-cut continuity.
- Held poses for readability, expressions and mouth shapes that follow actual cues.
- Mobile-safe composition and a separate sequence-level verification pass.
- A production handoff that distinguishes plans, previews and rendered results.

This is an instructional skill, not an animation engine, a rendering service, or a claim that a particular tool or platform will produce viral videos. It works with an existing renderer and native drawing/rigging workflow when available.

## Install

Place this repository in a project's `.agents/skills/motioncraft-2d/` directory, with `SKILL.md` at its root. Keep the companion documents beside it. In Codex, invoke the skill by name or ask for a character-led 2D animation. Enable only the rendering or media tools you actually need.

Suggested prompt:

> Use motioncraft-2d to plan and animate a 20-second vertical comedy scene about two people and a misplaced key. Make the walk grounded, show who holds the key in every shot, match the supplied dialogue, and run the visual QA checklist before export.

## Files

- [SKILL.md](SKILL.md): task-selection and executable production workflow.
- [QA.md](QA.md): checklists, test methods and completion criteria.
- [EXAMPLE.md](EXAMPLE.md): an original miniature worked example.

## Scope

The documents are original, tool-neutral instructions. No external code, third-party media, or project-specific assets are distributed here. Choose media and software with appropriate usage rights. MotionCraft 2D is an independent skill and is not affiliated with other projects using similar names. No guarantee of impressions, retention, or audience growth is made.

## Reading and influences

The approach arose from a prior review of general animation, staging and short-video production techniques. These are optional reading links, not dependencies, required downloads, or endorsements:

- [TikTok Creative Codes](https://ads.tiktok.com/business/en/creative-codes) and [YouTube Shorts discovery guidance](https://support.google.com/youtube/answer/11914225): platform context, framing and storytelling guidance (not a promise of performance).
- [video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft), [stickman-video-director](https://github.com/doorlessai/stickman-video-director), [explainer-video](https://github.com/doorlessai/explainer-video), [video-production-skills](https://github.com/Pluviobyte/video-production-skills), [kanvis-cut](https://github.com/Kanvis-chen/kanvis-cut), [videos](https://github.com/shener141/videos), and [animated-story-video](https://github.com/anupam1310/animated-story-video): prior methodological reading on shot structure, animation, timing, contacts, and technical review. These links provide acknowledgement, not an assertion that the projects are all licensed the same way.

No code, prompts, visual assets or other files from those repositories are included. Before integrating any external component, independently verify its current source, license and version; do not run unknown installation scripts.
