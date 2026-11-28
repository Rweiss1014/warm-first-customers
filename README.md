# Warm First Customers

A free skill for Claude Code and Codex that helps you decide who to reach out to next, starting with people who already know your work.

If you sell a workshop, a course, coaching, consulting or a service, you may already have useful conversations to pick back up. This skill helps you look through the information you provide, find unanswered questions, check who fits your offer and draft a thoughtful note.

You get a short list with reasons you can check. You review the drafts and decide what to send.

## What it helps you do

- Get clear about what you sell, who pays for it and what they receive.
- Find questions or requests that need an answer before anyone gets a sales message.
- Work through past buyers, attendees, replies and other existing connections before researching strangers.
- Check whether each person fits the offer, whether the information is current and whether there is a real reason to reach out.
- Draft a short personal note and keep the next step in one Markdown table.

Each run returns up to ten prospects. It can return fewer, or none, when the evidence does not support a useful introduction. Its scores organize the evidence; they are not probabilities of a sale.

## Quick setup

You need Claude Code or Codex already installed. The skill itself is free, plain Markdown. There is no installer, package or API key to set up for it. Your AI tool's normal access and usage costs still apply.

1. Download this repository with **Code → Download ZIP**, then extract it.
2. Rename the extracted folder `warm-first-customers`.
3. Copy that folder into the location for your tool below. Keep `SKILL.md`, `references/` and `examples/` together.

| Tool | Personal skill folder |
|---|---|
| Claude Code | `~/.claude/skills/warm-first-customers/` |
| Codex | `~/.agents/skills/warm-first-customers/` |

Here, `~` means your user home folder. On Windows, for example, the Codex path is `C:\Users\YOUR-NAME\.agents\skills\warm-first-customers\`.

Check that `SKILL.md` is directly inside `warm-first-customers`, rather than inside another nested folder. If the skill does not appear, restart your tool and ask it to use `warm-first-customers`.

These are local installation paths. See the current [Claude Code skill instructions](https://code.claude.com/docs/en/skills) and [Codex skill instructions](https://developers.openai.com/codex/skills/) if your setup is different.

## Try it with your own offer

Start with the skill name, then describe your offer. Here is an example you can adapt:

```text
Use warm-first-customers to help me choose who to contact about my
two-hour workshop for new managers. It costs $1,500 for a team, and
the head of learning or HR approves it. Participants practice giving
clear feedback using situations from their own work.

I'll provide a small, redacted set of past workshop replies and my
do-not-contact list. First find anything I still owe someone an
answer to. Then return up to five suitable prospects, explain the
evidence for each and draft a short note for me to review. Do not
send anything. Tell me what you could not verify.
```

You can see a complete fictional run in the [training consultant example](examples/training-consultant-team-ai-workshop.md).

## What to give it

Start with a small set of notes, replies or exports you are allowed to use. Remove details that are not needed for the task. The skill cannot read an inbox you have not supplied, and installing it does not connect an account.

Keep your prospect table and do-not-contact list in a private working folder, outside this repository. The AI tool you use determines how your inputs are processed; the skill does not change that tool's privacy settings.

## Before you send anything

The skill instructs your agent to keep declined contacts, current clients, your employer and other excluded people off the outreach list. An unanswered service request takes priority over a pitch.

It does not send messages, publish posts, scrape contacts, buy data or operate a signed-in social account. Email drafts use only an address the person published or gave you. You still check the sources, the recipient, the wording and the applicable channel rules before sending.

These are instructions for an AI agent, not a technical lock. Review what it produces. A job title, a connection or a high score does not prove that someone wants to buy.

## Inside the folder

- [SKILL.md](SKILL.md): the complete workflow.
- [Warm ladder](references/warm-ladder.md): where to look first and how to check freshness.
- [Triggers](references/triggers.md): possible reasons to reach out now.
- [Outreach](references/outreach.md): short notes for a person to review.
- [Pacing and compliance](references/pacing-and-compliance.md): channel checks and source links.
- [Ledger](references/ledger.md): a private tracking table and weekly review.

Made by **Rachel Weiss / [E.M. Designs](https://emdesigns.ai/?src=gh-1127-warm-first)**. I build learning games and teach people to build with AI.

Free to use and adapt under the [MIT license](LICENSE).
