# Ready Enough

*Know when to stop reviewing and start doing.*

You've reviewed the plan three times. Each review turned up something new. You're about to type “Can you take one more look?”

**That's when to use Ready Enough.**

You'll get **one concrete next step** and a reason. If you need to wait, you'll also hear what would change the answer. You decide whether to act.

## Try it in a fresh chat

[Install the skill](#installation), then copy the example for your app into a new chat.

**Codex**

```text
$ready-enough I've rewritten my book club invitation five times. The time and place are confirmed, and everyone's waiting. Should I polish the opening or send it now?
```

**Claude Code, Antigravity App, or Antigravity CLI**

```text
/ready-enough I've rewritten my book club invitation five times. The time and place are confirmed, and everyone's waiting. Should I polish the opening or send it now?
```

**Antigravity IDE** — Mention the skill by name in your prompt.

```text
Use ready-enough. I've rewritten my book club invitation five times. The time and place are confirmed, and everyone's waiting. Should I polish the opening or send it now?
```

You might get a reply like this:

> **Send the invitation as it is.**
>
> The time and place are clear, and a catchier opening won't change anyone's plans.

**Already discussing a plan?** Stay in that chat and send just the first part of your example (`$ready-enough`, `/ready-enough`, or `Use ready-enough`).

## Would another review change what you do today?

Imagine the next review came back with the opposite advice. If you'd still take the same next step, go ahead. If the answer would only change a later decision, save the check for then.

## Ready enough for what?

If you're weighing two different decisions, name the one you're making now.

Your CSV importer splits `"Lee, Sam"` into two fields. A new parser handles that row correctly. You still have last month's accepted files.

`$ready-enough Can I start the fix?`

> **Add a failing regression test for `"Lee, Sam"`.**
>
> You know the expected result. Compatibility with older files matters when you switch parsers.

`$ready-enough Can I make the new parser the default?`

> **Compare both parsers on the failing row and the saved files first.**
>
> One corrected row tells you little about the other files people rely on.
>
> **When to reconsider** — Switch if the bug is fixed and all other changes are expected. Otherwise, keep the current default and inspect the first mismatch.

## Installation

To try it without installing anything, open [SKILL.md](SKILL.md) and copy everything from “Use this conversation” onward into a chat where you've discussed a plan.

For repeated use, run the command for your agent in a terminal with Git installed.

### [Codex](https://learn.chatgpt.com/docs/build-skills) and [Google Antigravity](https://antigravity.google/docs/skills/)

Both tools read the same skills directory. If you already installed Ready Enough here for Codex, you can skip this step.

```sh
git clone https://github.com/Raymond8196/ready-enough.git ~/.agents/skills/ready-enough
```

[Try the example for your app](#try-it-in-a-fresh-chat).

### [Claude Code](https://code.claude.com/docs/en/skills)

```sh
git clone https://github.com/Raymond8196/ready-enough.git ~/.claude/skills/ready-enough
```

[Try the Claude Code example](#try-it-in-a-fresh-chat).

## Inspiration

Inspired by [Matt Pocock's `grill-me`](https://github.com/mattpocock/skills/blob/main/docs/productivity/grill-me.md). Reach for `grill-me` when you're working out what you want to do. Reach for `ready-enough` when you're wondering whether to start.

[MIT License](LICENSE)
