# Claude skills from talks

Free Claude skills made from popular talks. Every rule quotes the speaker and links to the second it's said, so you can check it before you trust it.

Made with [ReelRead](https://reelread.tech/?ref=github). Want one from a talk you love? Your first one is free, no sign-up.

## The skills

| Skill | From | Use it when |
| --- | --- | --- |
| [Speak so people want to listen](skills/speak-so-people-listen-julian-treasure/SKILL.md) | Julian Treasure, TED (about 10 min) | You have a pitch, a talk or a hard conversation coming up |
| [Startup budgeting and break-even](skills/startup-budgeting-cliff-ennico/SKILL.md) | Cliff Ennico, Starting a Small Business, Part 5 | You're pricing, budgeting or checking if a small business can pay you |

More coming. Open an issue with a talk you keep rewatching and I'll add it.

## Install

**Claude Code**

```bash
mkdir -p ~/.claude/skills/speak-so-people-listen
curl -s https://raw.githubusercontent.com/mukeshsarwa33-droid/claude-skills-from-talks/main/skills/speak-so-people-listen-julian-treasure/SKILL.md \
  -o ~/.claude/skills/speak-so-people-listen/SKILL.md
```

**Claude app**

Download the skill's folder, zip it, and upload it in Claude's Skills settings. Claude picks it up when your question matches the skill's description.

**ChatGPT or Cursor**

Paste the file into custom instructions or a project rules file. It's plain markdown.

## How these are made

1. ReelRead pulls the captions from the YouTube video.
2. It pulls out the speaker's decision rules ("when X, do Y, because Z").
3. Each rule keeps the speaker's own words and the timestamp, so you can click through and check.

Read every file before you install it. These are AI-written from auto-captions, so some rules come out better than others. If a rule is wrong, open an issue with the timestamp and I'll fix it.

## Credit

All ideas belong to the speakers. Each file names the speaker and links the original video. The speakers haven't reviewed or endorsed these files. If you're a speaker and want a file changed or removed, open an issue and I'll do it the same day.

## Make your own

Paste a YouTube link at [reelread.tech](https://reelread.tech/?ref=github). First skill free with no sign-up, then 3 free a month. Free videos can be up to 29 minutes.
