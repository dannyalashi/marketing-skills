# Marketing skills for AI agents

Eleven marketing skills that teach an AI agent (Claude Code, Claude, or any agent that reads skill files) to do marketing work the way an experienced growth lead does it.

Each skill is a short, plain-language playbook: what to ask first, the method, the shape of the answer, and the rules it must not break. They come from 15 years of growth and marketing work in banking, an agency and startups, and from taking three AI products to market solo.

| Skill | What it does | Use it when |
| --- | --- | --- |
| [campaign-brief](skills/campaign-brief/SKILL.md) | Turns a goal into a brief a team can run: one main metric, funnel, message, channels, budget split, tests | Planning a campaign or deciding how to spend a budget |
| [performance-review](skills/performance-review/SKILL.md) | Reads Google Ads, Meta, TikTok or GA4 numbers and decides what to keep, cut, fix and where money moves | Results are in and someone asks "how is it doing?" |
| [lifecycle-sequence](skills/lifecycle-sequence/SKILL.md) | Designs onboarding, activation and win-back messages with triggers, timing, copy and stop rules | New sign-ups are not becoming active customers |
| [gtm-launch](skills/gtm-launch/SKILL.md) | Builds a go-to-market plan: positioning, first buyers, the first channel, pricing logic, the first 90 days | Launching a product or entering a new market |
| [partnership-pitch](skills/partnership-pitch/SKILL.md) | Plans a co-marketing, licensing or platform partnership and writes the pitch | You want a partner's audience, trust or distribution |
| [seo-ai-search](skills/seo-ai-search/SKILL.md) | Makes a site easy for Google and AI assistants to read and cite | Improving search, or launching a site that needs to be found |
| [short-video](skills/short-video/SKILL.md) | Plans Reels, TikTok and Shorts (hooks, script, shot list, creator brief) and edits them with an AI coding agent | You need video ads or content, and editing is the bottleneck |
| [ai-video-production](skills/ai-video-production/SKILL.md) | Makes a finished video with AI: key frames in ChatGPT, motion in Google Flow, assembly with Claude Code, voice and sound from ElevenLabs | You want an ad or promo made with AI tools, start to finish |
| [email-automation](skills/email-automation/SKILL.md) | Sets up email automation that stays safe: triggers, send rules and caps, consent, SPF, DKIM and DMARC, testing and monitoring | You want emails to run on their own without spamming or landing in spam |
| [whatsapp-instagram](skills/whatsapp-instagram/SKILL.md) | Plans marketing and customer messaging on WhatsApp and Instagram: opt-in, templates, the 24-hour window, comment-to-DM, click-to-message ads | You sell or support customers in chat |
| [whatsapp-ai-agent](skills/whatsapp-ai-agent/SKILL.md) | Designs an AI agent for WhatsApp that takes orders, bookings and payments, with owner commands, a person in the loop and low AI cost | You want an AI assistant answering customers on WhatsApp |

## What makes them different

- **Activation over sign-ups.** Every skill measures customers who actually use the product, not clicks or opens.
- **No invented numbers.** The agent must use your figures or label its own as assumptions.
- **A decision at the end.** Each skill ends with what to do next, not just a report.
- **Plain words.** Written so a finance manager or a founder can read the output.

## Install

**Claude Code (one project):** copy the `skills` folder into your project's `.claude/skills/`.

**Claude Code (all projects):** copy each skill folder into `~/.claude/skills/`.

```bash
git clone https://github.com/dannyalashi/marketing-skills.git
cp -r marketing-skills/skills/* ~/.claude/skills/
```

Then ask in plain words, for example: "Plan a campaign for our new savings account, USD 50K over 6 weeks." The agent picks the right skill from its description.

**Other agents:** each `SKILL.md` is plain Markdown. Paste it into the agent's instructions or system prompt.

## Example

See [examples/campaign-brief.md](examples/campaign-brief.md) for a full input and output, using a made-up company.

## About

Made by Aldhany Alashi: 15 years in growth and product marketing, now building AI products with AI coding agents. More at [github.com/dannyalashi](https://github.com/dannyalashi).

MIT licensed. Use them, change them, share them.
