---
name: motioncraft-2d
description: Plan, stage, animate, repair, and verify expressive 2D character shorts with grounded full-body motion, understandable action, prop continuity, dialogue timing, lip sync, vertical framing, captions, and render QA. Use for animated sketches, explainers with acting, character-led social videos, storyboards, or improving an existing 2D sequence.
---

# MotionCraft 2D

Treat a shot as an acting problem: a character wants something, encounters resistance, changes intention, and leaves the scene in a new state. Motion supports that change. Build for the chosen medium instead of forcing an established project into a new renderer.

## 1. Lock the brief

Determine duration, aspect ratio, audience, tone, style, available characters/assets, dialogue source, renderer and deliverable. For unspecified mobile shorts, start with 20–35 seconds at 1080 × 1920, 30 fps. Use accessible assets or original artwork; keep the user's voice, assets and renderer where appropriate. Separate requested changes from elements that should remain unchanged.

Distinguish a planning-only task from a render request. If render tools or assets are unavailable, deliver a labeled plan and say which output could not be verified. Never call a storyboard an exported video.

## 2. Define the story before animating

Write one sentence each for the goal, obstacle, turn and visible consequence. Establish location, cast and subject by the first meaningful shot. Try two opening concepts: an unexpected action/object, or an unusual reaction whose cause is temporarily hidden. Prefer an opening that reads immediately without sound and makes a fair promise to the viewer. Establish the question early, provide new readable information every few seconds, and resolve it through an action rather than an explanatory speech. Keep decorative inserts, branding and transitions subordinate to the story.

Write timing as planned, then replace it with measured timing when audio or footage exists. For short vertical sketches, inspect the first frame and opening seconds at phone scale before rendering expensive sequences. Avoid formulas that imply guaranteed engagement.

## 3. Build a performance timeline

Create a table with: shot ID; in/out time or frame; camera/framing; actor goal; primary action; contact/prop state; dialogue; sound cue; subtitle; incoming/outgoing pose. Use integer frame boundaries at the target fps. Define boundaries as half-open intervals [start, end) and derive seconds from frame numbers.

For speech-driven work, record or ingest authorized voices first. Listen to the take; align gestures, cuts, holds and reactions to actual syllables, breaths, hesitations and pauses. Keep distinct speakers intelligible. Flag missing recordings as placeholders and avoid speeding up speech simply to hit estimated duration. Plan mouth poses against real phoneme or syllable cues; do not make silent characters mouth another speaker's words.

## 4. Design and block the scene

Establish a compact character sheet with silhouettes, body proportions, dominant hand, facial landmarks and neutral/expressive poses. Build a simple rig with separate limbs, torso, head, eyes, brows and mouth where the style supports it. Keep joint seams and hand shapes readable at final resolution.

Block each action from contact to contact with key poses: preparation, main movement, result, recovery/hold. Choose a line of action and a clear weight-bearing leg. Keep bone lengths and joint limits consistent; when changing level (sitting, standing, crouching), establish the new support surface before transferring weight. Give the audience enough time to read important poses. Preserve scene-scale landmarks, stable floor plane and actual camera direction.

Review a low-cost animatic before detailing the rig. The event chain must work even when viewed silently in grayscale.

## 5. Animate the whole body

Start from hips/root and shoulder orientation, then place limbs and details. For each walk step, identify plant, compression, passing pose and rise; swing the other foot along a lifted path, set it down before shifting load, and animate opposing arm swing unless a prop constrains it. During support, hold the foot in world space unless intentional sliding is part of the action. Weight shifts should lead or accompany steps; the head and arms should not remain mechanically frozen.

Use anticipation, compression and recovery to make abrupt actions legible. Ease acceleration and deceleration; leave a crisp impact or stop when needed. Apply secondary motion selectively to torso, elbows, wrists, hair or accessories with bounded spring-like settling. Avoid blanket overshoot, jitter, rubber joints and excessive bouncing. Let held poses breathe through subtle weight, gaze or breathing changes.

For reaches and handoffs, track the object's identity, owner, hand, world-space contact point and orientation. Lead the reach with look/shoulder, plant the receiving hand, transfer the object at a visible contact, then release the giver's grip. Do not parent a prop to two hands simultaneously or let it teleport between shots. For unsupported room-space props, keep their transforms stable until interaction justifies movement.

For expressions, establish what changes first: gaze, brows, jaw, shoulders. Use blinking and eye focus where motivated. Map minimal mouth shapes to voiced segments and include relaxed closure or rests during gaps. A cartoon may simplify anatomy while preserving clear forces, contact and intent.

## 6. Maintain continuity and framing

Before every cut, compare character screen direction, gaze target, floor location, stance, handedness, object ownership and scene geography. If a direction change is intentional, show the turn or use a clear re-establishing shot. Keep important items in a consistent location until moved on screen.

Preview the composition in the delivery aspect ratio. Reserve adjustable margins for platform UI; avoid eyes, hands, props and caption collisions. Treat fixed safe-zone pixel values as rough previews, not universal platform specifications. Use an actual target-platform layout guide when available. Crop with intent; do not simply center-crop critical action. Captions follow cue timing, readable line length and contrast; never reveal a punchline before the speaker or action does.

## 7. Build, verify and deliver

Use the project's existing tools for editable source, rendering and audio. A common mobile delivery target is MP4/H.264 (yuv420p), AAC at 48 kHz, and fast-start metadata, if the requested platform and available encoder support it. Render an animatic or short diagnostic sequence (several steps, a stop or rising motion, one prop interaction and a reaction) before high-cost final output. Freeze random seeds and use absolute frame time; cache immutable backgrounds and render in independently reproducible segments. Save source and timing before the expensive export. Re-render only changed segments when continuity allows, then inspect every seam. Compare the rendered frames with the timeline, not only the source code.

Read [QA.md](QA.md) and run relevant checks. Examine critical contact frames immediately before, at and after each interaction; view cuts consecutively; play the final clip at normal speed and review sound and subtitles on a small display. Validate duration, dimensions, fps and full A/V decode where files and compatible tools exist. Preserve approved audio without altering it unless requested; only use audio and assets supplied or appropriately cleared for the task.

Return requested assets, an editable project when feasible, exported media if actually rendered, caption file if requested, and a short QA report: checks passed, issues corrected, untested checks, and any known limitations. Ensure the final output is not a stale preview. Avoid unsupported claims about quality metrics, platform distribution or actual viewer retention. If publication analysis is requested and actual analytics are available, compare like-length clips using the platform’s metric definitions; test one meaningful creative change at a time and do not infer causation from a single outlier. Do not invent engagement or artificially inflate traffic.
