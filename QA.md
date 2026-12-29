# MotionCraft 2D release checklist

Use this checklist on the actual deliverable. Mark each applicable item **pass**, **fail**, or **not tested**, with a frame/time or evidence note. A missing renderer does not count as a pass.

| Area | Test | Blocking issue |
|---|---|---|
| Story | Read the opening silently and answer: who, what changes, what question remains? | Confusing setup or unexplained ending |
| Timing | Check shot ranges in order; play transitions at normal speed. | Gaps, overlaps, omitted action |
| Weight | Inspect plant, passing, rise, next plant. Freeze several supporting-foot frames. | Foot skates unintentionally, actor floats or shifts unsupported |
| Contact | Inspect frames just before, during and after reach/handoff/impact. | Visible gaps, penetration, object jump or duplicate |
| Acting | Review silhouette, gaze, hands, face and body at final size. | Unreadable gesture/intent or frozen body in a moving shot |
| Continuity | Compare actor and prop state at each cut. | Unexpected direction, changed hand, vanished or duplicated prop |
| Speech | Compare audible syllables, rests and mouth cues; verify speaker identity. | Unheard lines, wrong speaker, visibly early/late mouth movement |
| Audio | Listen at normal speed and at low playback volume. | Dialogue masked, clipping or abrupt accidental cut |
| Mobile | Check first frame, ~1-second and ~3-second frames at phone size; review full composition. | Essential action or captions obscured by crop/UI |
| Captions | Inspect entrance/exit, line breaks, timing, legibility. | Wrong wording, overlapping text, premature reveal |
| Export | Probe resolution, fps and duration; decode all streams if feasible. | Corrupt file, missing stream, incorrect aspect or stale version |
| Final | Inspect final shot and last frames; compare to planned contextual ending. | Missing payoff, unintended black frames, end card cut |

## Shot state ledger

Record one row for each important beat:

```
frame | actor position/facing | load-bearing foot | gaze | right hand | left hand | prop ID + owner + pose | mouth cue | next action
```

For continuous contact, review the entire range, including the frame that releases contact. Annotate intentional stretches, slides, squash effects and stylized cheats rather than marking them as physical errors.

## Technical verification examples

For an existing local MP4, these read-only commands are optional when FFmpeg is installed:

```bash
ffprobe -v error -show_streams -show_format -of json final.mp4
ffmpeg -v error -i final.mp4 -map 0:v:0 -map 0:a? -f null -
```

Compare the probe against the actual delivery specification. A successful decode only proves stream integrity, not visual or narrative quality. Check the editable source package contains a runnable build command, required permitted assets and timing information; check the final file is the same version that was visually reviewed. Prefer an actual post-fix playback over a contact sheet alone.

## Exit criteria

Fix all story, continuity, critical contact and technical blocking issues that can be reproduced. Retest the affected sequence after fixes. Document actual checks and unresolved limits. A static image, animatic or planned estimate may be delivered if requested but must not be described as a completed tested animation.
