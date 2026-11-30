---
name: ai-video-production
description: Produce a finished video with generative AI tools in one pipeline, from key frames made in ChatGPT image generation, to clips animated in Google Flow, to assembly, timing and captions with Claude (Claude Code), to voice-over, music and sound effects from ElevenLabs. Use when someone wants an ad, promo, explainer or social video made with AI tools, asks how to chain ChatGPT images, Flow, Claude and ElevenLabs, or needs a storyboard, prompts and an edit plan for an AI-made video.
---

# AI video production

Each tool in the chain is good at one thing. ChatGPT makes still images you can control. Flow turns stills into motion. Claude plans the whole thing and assembles it precisely. ElevenLabs gives it a voice and sound. The skill is in the hand-offs: every step must lock something down before the next one starts, or the video drifts and has to be remade.

## The pipeline

```
Brief and storyboard  ->  Key frames      ->  Motion          ->  Edit and assembly  ->  Voice and sound   ->  Final mix
(Claude)                  (ChatGPT image)     (Google Flow)       (Claude Code)          (ElevenLabs)          (Claude Code)
```

Claude appears twice on purpose: it plans before the first image and it assembles after the last clip.

## Ask first

1. **What the video is for**: an ad, a product promo, an explainer, a social post. One goal.
2. **Platform and format**: 9:16 for Reels, TikTok, Shorts and Status; 16:9 for YouTube and websites; 1:1 or 4:5 for feeds.
3. **Length**: most ads 15 to 30 seconds, explainers up to 60 to 90.
4. **The brand**: colours, fonts, logo, product photos, any person or mascot that must look the same in every shot.
5. **The language and voice** the audience expects.
6. **Rules**: claims that need proof, and whether the platform requires AI-made content to be labelled.

## Method

### 1. Brief and storyboard (Claude)
- Write the script as numbered beats, one idea per beat, each with a start time and a maximum length in seconds.
- Turn each beat into a frame: what is seen, what is said, the on-screen text.
- Write a **style sheet** once: palette, lighting, camera style, look of any recurring character or product. Every image and video prompt will reuse it word for word.
- Get the storyboard approved before generating anything. Changing a still is cheap; changing a finished clip is not.

### 2. Key frames (ChatGPT image generation)
- Make one still per beat, in the final aspect ratio.
- Start every prompt with the style sheet, then the scene. Upload the approved character or product image as a reference for each frame so it stays consistent.
- Make the first and last frame of a shot when the motion matters (a product turning, a door opening): Flow can animate between them.
- Keep text out of the image; add real text later in the edit, where it stays sharp and editable.
- Show the frames as a numbered storyboard sheet and get approval.

### 3. Motion (Google Flow)
- Bring the approved stills into Flow and animate them into short clips, describing the camera move and the action, not the whole scene again.
- Use the first and last frame together when the shot must land on a specific image.
- Generate several takes of each shot and pick the best; extend or chain shots only where the story needs a longer move.
- Check every take for warped hands, faces, logos and text before keeping it.
- Export clips at full quality and name them by beat (`B03_take2.mp4`).

### 4. Edit and assembly (Claude Code)
- Put the clips, music, voice and assets in one project folder with the storyboard and style sheet.
- Ask Claude Code to assemble the timeline with ffmpeg (or a code-based editor such as Remotion for animated text and graphics): cut each clip to its beat, add transitions, place on-screen text and the logo end frame, keep everything inside the platform's safe zone.
- Render a short low-resolution preview first and review it on a phone.

### 5. Voice, music and sound (ElevenLabs)
- **The voice follows the frames, never the reverse.** The beat timings are fixed; write the voice-over to fit them, with a maximum length per line.
- Generate the whole voice-over as **one take**, with a clear pause between lines, so the voice, level and mood stay the same throughout. Do not mix lines from different takes.
- Spell numbers and brand names the way they should be said.
- Add music and sound effects (whooshes, taps, notification sounds) that match the cuts.
- Only use voices you have the rights to, and never clone a real person's voice without their written consent.

### 6. Final mix (Claude Code)
- Find the pauses in the voice-over, cut it into lines and place each line at its beat's start time without stretching it.
- Show a timing table before the final render: line, its length, its maximum, its start time, what is on screen.
- Add burned-in captions that match the voice exactly, balance voice over music, and render the final in each format needed, plus a smaller preview file for phones.

## Output

```
Brief         goal, platform, format, length, audience
Style sheet   palette, lighting, camera, characters and products
Storyboard    each beat: time, frame, voice line (max seconds), on-screen text
Image prompts one per frame, style sheet first, references named
Flow prompts  one per shot: camera move, action, first/last frame
Edit plan     timeline, text, logo, safe zones, preview
Voice script  numbered lines with pauses, pronunciation notes
Timing table  line, length, max, start, what is on screen
Deliverables  final files per format, preview file, captions file
```

## Rules

- Approve stills before motion, and motion before the final mix. Never render the final until the timing table is approved.
- Change only what was asked in each revision, and keep a copy of every approved version.
- No invented claims, reviews or results on screen or in the voice-over.
- Label AI-generated content where the platform or the law requires it.
- Only use logos, products, music, faces and voices you have the rights to.

## Where this comes from

Producing promo videos for Sosmed AI: storyboards approved frame by frame, a voice-over written to fit fixed frame timings and recorded in ElevenLabs as one take, lines placed by finding the pauses and checking each against its time slot, rendered and reviewed as phone previews; and creative production at a creative and digital advertising agency where AI-assisted design and video held margins as it grew.
