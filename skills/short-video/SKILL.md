---
name: short-video
description: Plan and edit short-form video for Reels, TikTok, YouTube Shorts and paid social, covering the hook, script, shot list, on-screen text, captions, creator brief (KOL, KOC, UGC), editing with an AI coding agent (Claude Code, Codex) and how to test and measure. Use when someone asks for a video ad, a TikTok or Reels script, a creator or influencer brief, a content calendar for short video, or how to edit video faster with AI.
---

# Short-form video

A short video has about two seconds to earn the next five. Everything in the plan serves three moments: the hook that stops the scroll, the middle that proves the point, and the end that tells people exactly what to do.

## Ask first

1. **The goal**: sales, sign-ups, app installs, followers or awareness. One goal per video.
2. **The platform and placement**: organic Reels or TikTok, paid ads, Shorts, Stories. Each has a different length and safe zone.
3. **Who it is for** and what they care about right now.
4. **What there is to work with**: product footage, a creator, a budget, a brand guide, photos only.
5. **Rules**: claims that need proof, regulated categories, music rights, disclosure for paid creators.

## Method

1. **Write five hooks before anything else.** The first line or image decides whether anyone watches. Types that work: a problem said out loud, a surprising result shown first, a question the viewer is already asking, a "before and after", a direct call-out of who it is for. Pick the strongest two to test.
2. **One idea per video.** If the script needs "and also", it is two videos.
3. **Show, then tell.** The product in use in the first three seconds beats a logo. Real hands, real screens, real places.
4. **Script to the second.** Hook (0 to 2s), problem or promise (2 to 6s), proof (6 to 20s), call to action (last 3s). Keep most ads under 30 seconds and most organic pieces under 45.
5. **Design for sound off.** Burned-in captions on every line, key words on screen, text kept inside the platform's safe zone so buttons do not cover it.
6. **Match the creator to the job.** KOL (well-known creators) for reach and trust, KOC (everyday customers with a following) for believable reviews, UGC (customer-style videos made for the brand) for ads at volume. Brief the goal and the must-say points, then let the creator speak in their own way.
7. **Edit with AI, check with people.** Use AI tools to cut silences, generate captions, resize for each platform, make variations of the hook and draft b-roll or voice-overs. A person checks every claim, every caption and every face and voice used, and nothing goes out with a likeness or voice used without permission.
8. **Test in batches.** Same body, different hooks, so the test shows which opening works. Then keep the winning hook and test the offer or the ending.
9. **Measure what the goal needs.** For attention: how many watch past 3 seconds and to the end. For action: clicks, cost per real customer and the conversion after the click. A viral video that sells nothing failed the brief.

## Editing with an AI coding agent

An agent such as Claude Code or Codex can do most of a rough edit from plain instructions, using free tools on your computer. The person's job changes from editing to directing and reviewing.

1. **Set up a project folder** with `raw/` (recordings), `assets/` (logo, fonts, music you own, images), `out/` and a `style.md`.
2. **Write the style once in `style.md`** so every edit starts close: colours and fonts, caption size and how key words are highlighted, pacing (how tight the cuts are), how text and images enter and leave, and the frame layout for each platform. Without it the agent guesses.
3. **Ask for one job at a time**, in plain words: "remove the pauses", "add captions", "make a 9:16 version", "put the logo in the last 2 seconds".
4. **Common jobs and the tools behind them** (the agent writes the exact commands):
   - Find pauses: `ffmpeg -i raw/take1.mp4 -af silencedetect=noise=-30dB:d=0.4 -f null -`, then cut and join the spoken parts.
   - Captions: transcribe with Whisper to an `.srt` file, fix the text by hand, then burn it in with ffmpeg's `subtitles` filter.
   - Vertical version: `ffmpeg -i in.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" out.mp4`, keeping text inside the safe zone.
   - Animated text, icons and simple motion: build the scene in code (for example Remotion, or HTML rendered to frames) so changes are one instruction away.
5. **Sample first, then the full render.** Ask for a 10-second sample, review it, correct it, and only then render the whole video. It saves time and AI cost.
6. **Review every output** against the brief and a short checklist: captions match what is said, no claims or faces that should not be there, sound levels even, nothing hidden under platform buttons.
7. **Keep what worked.** Save the instructions that produced a good result in the project, so the next video starts from them.

## Output

```
Goal          one line, with the platform and placement
Hooks         5 options, the 2 to test marked
Script        a table: time, what is seen, what is said, on-screen text
Shot list     each shot, framing, who or what is in it, where
Captions      the full caption text for the post, with hashtags if organic
Creator brief goal, audience, must-say points, must-not-say points, deliverables, disclosure
AI edit plan  which steps AI does, which a person checks
Test plan     what varies, how long, how the winner is picked
Metrics       watch-through, clicks, cost per customer, conversion
```

## Rules

- No claims the product cannot prove, and no fake reviews or results.
- Paid creators always disclose the partnership, the way each platform requires.
- Only use music, footage, faces and voices you have the rights to.
- Write in the viewer's language and slang, and check it with a native speaker.

## Where this comes from

Running a creative and digital advertising agency where creator, content and performance marketing were the main growth engine, with a team organised around paid advertising, the influencer economy (KOL, KOC, UGC, affiliate) and creative production, and where AI-assisted design and video held margins as the agency grew.
