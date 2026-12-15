# Awesome Claude for Creators [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Copy-paste prompts, skills and workflows for creators, coaches and founders who use Claude to make content and run a business, with a strategy instead of a pile of tools.**

Most AI lists are 400 tools long. This one is short on purpose. Everything here is something you can use today, and every prompt is written to be pasted straight into Claude.

> Strategy before tools. Decide the outcome first, then pick the fewest tools that get you there.

## Contents

- [Start here](#start-here)
- [Prompts](#prompts)
  - [Strategy](#strategy)
  - [Content](#content)
  - [Voice](#voice)
  - [Business](#business)
- [Skills and workflows](#skills-and-workflows)
- [Video and visuals](#video-and-visuals)
- [Learn](#learn)
- [Rules worth keeping](#rules-worth-keeping)
- [Contributing](#contributing)

## Start here

- [What are Claude Skills?](https://support.claude.com/en/articles/12512176-what-are-skills): reusable instructions Claude loads when a task needs them. The fastest way to make Claude work your way every time.
- [Claude Code overview](https://docs.claude.com/en/docs/claude-code/overview): Claude on your own computer, able to read files, run scripts and build things for you. Not just for developers.
- [Prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview): the official guide to writing prompts that work.

## Prompts

Replace anything in `[brackets]`. Each prompt works best when Claude already knows who you are, so put your bio, offers and audience in a Project or a skill first.

### Strategy

**The one-question audit.** Use it before you buy another tool.

```
I'm thinking about adding [tool] to my business. Before I do, ask me questions one at a time until you can tell me: what outcome this is for, what I'd stop doing because of it, and whether a tool I already pay for does 80% of the job. Then give me a yes, no or not yet, with one sentence of reasoning.
```

**The 90-day focus.**

```
Here's everything I'm currently working on: [paste list]. My main goal for the next 90 days is [goal]. Sort the list into: keep, pause, delegate, delete. Be blunt. Then tell me the one thing that, if I did nothing else, would move the goal the most.
```

**The offer x-ray.**

```
Here is my offer: [paste sales page or description]. Act as a skeptical buyer who has been burned before. List the five questions you'd need answered before paying, then rewrite the first three lines of my page so they answer the most important one.
```

### Content

**Pillar finder.**

```
Here are my last 20 posts with their views and saves: [paste]. Group them into 3 to 5 content pillars based on what they're really about, not their surface topic. For each pillar, tell me what's working, what's not, and three post ideas that push it further.
```

**Hook lab.**

```
My post idea: [idea]. Write 10 hooks for the first line, each using a different pattern: contrarian, specific number, mistake, before and after, question, confession, myth, "nobody tells you", micro-story, direct callout. Mark the three you'd test first and say why.
```

**One idea, five formats.**

```
Turn this idea into: a 30-second Reel script with on-screen text, a 7-slide carousel outline, a LinkedIn post, a newsletter section, and three Story frames with a poll. Keep my voice from [paste 2 samples]. Don't repeat the same opening line across formats.
```

**Outlier breakdown.**

```
This post did [X]x better than this creator's usual: [paste caption and stats]. Break down why: the hook, format, topic timing and emotional payoff. Then give me three ways to use the same underlying idea in my niche, [niche], without copying it.
```

### Voice

**Build a voice profile.**

```
Here are 5 things I've written that sound most like me: [paste]. Build a voice profile I can reuse: sentence length, words I use and avoid, how I open and close, my humor, and 5 rules a ghostwriter would need. Then rewrite this draft in my voice: [draft].
```

**De-robot a draft.**

```
Edit this so it sounds like a person wrote it, not an AI: [paste]. Cut filler, hype words and anything that sounds like a LinkedIn template. Keep my meaning. Show me only the final version.
```

### Business

**Inbox to action list.**

```
Here are this week's client emails and DMs: [paste]. Pull out every promise I made, every question I haven't answered and every deadline. Give me a list sorted by what's due first, with a one-line draft reply for each.
```

**Discovery call prep.**

```
I have a call with [name, role, company] about [topic]. Here's what I know: [notes, links]. Give me: 3 smart questions only someone who did their homework would ask, the likely objection and how I'd answer it, and the one outcome I should steer the call toward.
```

## Skills and workflows

- [anthropics/skills](https://github.com/anthropics/skills): Anthropic's official skill examples. Read a few before writing your own.
- [outlier-radar](https://github.com/danielleroberts/outlier-radar): finds the Reels outperforming their own creator's baseline this week, rates them against your brief and writes your angle on each. Comes with a Claude skill.
- [anthropics/claude-code](https://github.com/anthropics/claude-code): Claude Code itself, with docs and examples.

## Video and visuals

- [Remotion](https://www.remotion.dev): make videos with code. Claude can write the code, so you can edit Reels by describing what you want.
- [HyperFrames](https://github.com/heygen-com/hyperframes): HTML-based video compositions that render to MP4.
- [Apify](https://apify.com): ready-made scrapers for public social data. Useful for research workflows like outlier-radar.
- [Hookcut](https://github.com/CancelYourSaas/hookcut-mcp): an MCP server that turns long videos into branded, captioned vertical shorts, with Claude picking the moments.
- [Slidecut](https://github.com/CancelYourSaas/slidecut-mcp): an MCP server that makes TikTok and Instagram photo slideshows, with Claude writing the slides.

## Learn

- [Anthropic Learn](https://www.anthropic.com/learn): free courses on using Claude well.
- [anthropics/courses](https://github.com/anthropics/courses): hands-on courses, including prompt engineering.
- [anthropics/anthropic-cookbook](https://github.com/anthropics/anthropic-cookbook): recipes for building with Claude.

## Rules worth keeping

1. **Outcome first, tool second.** If you can't say what a tool is for in one sentence, you don't need it yet.
2. **Fewer tools, deeper use.** One assistant that knows your business beats ten that don't.
3. **Never automate trust.** Apologies, pricing calls, hard conversations: those stay human.
4. **Your voice is the moat.** Use AI to go faster, not to sound like everyone else.
5. **Inspiration, never imitation.** Study what works, then make it yours.

## Contributing

Know a prompt, skill or workflow that earns its place? Open a pull request. Keep it short, tested and useful to a creator who isn't a developer. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

<div align="center">

**Made by [Danielle Roberts](https://linktr.ee/daniellerobertsai)**, AI strategist and author of [*BECOME*](https://www.amazon.com/dp/B0GX2VZNJB)

[The Clarity Lab](https://www.skool.com/the-clarity-lab-4099) · [Shop](https://stan.store/daniellerobertsai) · [Strategy Before Tools newsletter](https://www.linkedin.com/newsletters/strategy-before-tools-7496366458847936512/) · [All links](https://linktr.ee/daniellerobertsai)

[Instagram](https://www.instagram.com/daniellerobertsai/) · [TikTok](https://www.tiktok.com/@danielletrinaroberts) · [LinkedIn](https://www.linkedin.com/in/danielletrinaroberts/) · [Facebook](https://www.facebook.com/DanielleTrinaRoberts) · [Pinterest](https://www.pinterest.com/DanielleRobertsAI/)

</div>
