# bullshitter

Some guy on YouTube says he made $10K last month with a faceless channel. For $49, he’ll show you how.

**Before you buy the course: is he bullshitting you?**

Drop the link into your AI assistant. `bullshitter` checks what the creator said, what they actually showed, and what they want you to buy. Even if the $10K is real, that still leaves the $49 question: what makes him think *you’ll* earn it?

It’s an [Agent Skill](https://agentskills.io/) for YouTube videos, Shorts, Reels and other social posts. You get a short summary, a verdict, and the timestamps or sources behind it.

The instructions are plain Markdown and work with any AI provider, including Anthropic (Claude), OpenAI (the provider behind Codex and ChatGPT), and models you run locally. Automatic skill discovery and access to videos depend on the **app** you use. In a chat without skill support, paste the [instructions](skills/bullshitter/SKILL.md) along with the transcript or screenshots you want checked.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add viktorstiunovs/bullshitter-skill --skill bullshitter
```

Or copy the [`bullshitter` folder](skills/bullshitter/) to the location for your app below. Start a new session, then try a prompt with a real video URL in place of `<link>`.

| App | Install for your user | Example prompt |
| --- | --- | --- |
| Claude Code (Anthropic) | `~/.claude/skills/bullshitter/` | `/bullshitter <link>` |
| Codex (OpenAI) | `~/.agents/skills/bullshitter/` | `Use $bullshitter on <link>. Does the dashboard show monthly or lifetime revenue?` |
| OpenCode (your configured provider) | `~/.config/opencode/skills/bullshitter/` | `Use the bullshitter skill on <link>. Does the evidence support what the creator is selling?` |

## Tools

For YouTube captions, use whichever command reports Python 3 on your machine: `python --version` or `python3 --version`. In the environment your assistant uses, run `python -m pip install youtube-transcript-api` or `python3 -m pip install youtube-transcript-api`, respectively. No YouTube API key is needed.

For other supported sites or caption fallback, use `yt-dlp`; for inspecting on-screen evidence, use a video player or `ffmpeg`. Web access lets the assistant check claims against outside sources. If the link is inaccessible, you can supply a transcript and screenshots instead.

## Reading a verdict

**Checks out**, **Probably legit**, **Sounds fishy**, and **Most likely bullshit** rate the pitch in the post. **Can't tell** means the evidence or access is insufficient to decide. **Not applicable** means there's no relevant real-world claim to judge.

A screenshot labeled “Lifetime” presented as last month's revenue can contradict a pitch. A screenshot the assistant couldn't inspect tells you only that it couldn't verify the figure.
