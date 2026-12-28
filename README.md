# Ready Enough

*Know when to stop reviewing and start doing.*

You've got a plan. You're about to ask your AI to review it one more time.

Ready Enough is a small skill for Codex and Claude Code. It gives you **one next step** and a reason. If you should wait, it tells you what would change the decision.

After [installation](#try-it), call it in the same conversation with `$ready-enough` (Codex) or `/ready-enough` (Claude Code).

## What it looks like

You've rewritten a book club invitation three times. The room is booked, everyone is waiting for the details, and you're still unsure about the opening line.

> **Send the invitation as it is.**
>
> The time and place are clear, and a catchier opening won't change anyone's plans.

## Ready enough for what?

Your CSV importer splits `"Lee, Sam"` into two fields. A new parser handles that row in a quick experiment. You still have last month's accepted files.

**Can I start the fix?**

> **Add a failing regression test for `"Lee, Sam"`.**
>
> You know the expected result, and a compatibility check can wait until you're ready to switch parsers.

**Can I make the new parser the default?**

> **Compare both parsers on the failing row and the saved files first.**
>
> One corrected row tells you little about the other files people rely on.
>
> **When to reconsider** — Switch if the bug is fixed and all other changes are expected. Otherwise, keep the current default and inspect the first mismatch.

## Try it

To try it without installing anything, open [SKILL.md](SKILL.md) and copy everything from “Use this conversation” onward into a chat where you've discussed a plan.

For repeated use, run the command for your agent in a terminal with Git installed.

### [Codex](https://learn.chatgpt.com/docs/build-skills)

```sh
git clone https://github.com/Raymond8196/ready-enough.git ~/.agents/skills/ready-enough
```

Invoke with `$ready-enough`.

### [Claude Code](https://code.claude.com/docs/en/skills)

```sh
git clone https://github.com/Raymond8196/ready-enough.git ~/.claude/skills/ready-enough
```

Invoke with `/ready-enough`.

## The question behind it

> If another review reached the opposite conclusion, would I do anything differently today?

If it would only change a later decision, save the review for then. Ready Enough gives advice based on the conversation. You decide whether to act.

[MIT License](LICENSE)
