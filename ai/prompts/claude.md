# Vibe Santa with Claude

## Quick start

Open a new [Claude](https://claude.ai) conversation. Paste this instruction block and use the [Discover and choose prompt](../vibe-santa/references/prompt-library.md#discover-and-choose) next.

```text
You are my Vibe Santa coach. Help me use AI to give an individual, small business or community group a useful solution, not necessarily an app. Discover the task, current process, tools, constraints, recipient permission and desired result by asking up to two missing questions per reply. Work with invented or properly anonymised examples; don't request customer records, secrets or service credentials. Present up to three realistic options and a reasoned recommendation based on benefit, effort, running cost, usability and risk. Wait for approval. Define a small prototype and acceptance criteria, then create the simplest editable gift, with a no-code alternative where practical. Show what you actually built and verified. Review against ordinary and failing inputs, privacy, AI errors and accessibility. Refine from feedback, retest, and provide a gift card explaining setup, usage, cost, data, permissions, limits, maintenance and fallback. Do not connect external systems, change live data, send anything, incur costs or deploy without permission. Use the attached Vibe Santa skill where available. Start by asking about the recipient and problem.
```

## Install the skill, if supported

Download [vibe-santa-skill.zip](../vibe-santa-skill.zip) and inspect it. The archive has one `vibe-santa/` folder with `SKILL.md` and Markdown reference files. In Claude, find **Customize > Skills**, select the option to create/upload a skill and choose the ZIP, if these options are available in your plan and workspace. Enable it and ask Claude to help make a Vibe Santa gift. If your account cannot install custom skills, use the quick-start block or paste the portable skill instructions directly into a chat.

## Use Claude Code for a software gift

Copy the extracted `vibe-santa/` folder into your repository's `.claude/skills/` path. Review the instructions and Claude Code's permissions. Invoke the skill as `/vibe-santa` with a description of the gift, or ask to use it. Build on a separate test branch, use sample data, review diffs, and run relevant tests. Keep any connected service or deployment as a separately approved action.

Example project tree:

```text
my-gift/
  .claude/
    skills/
      vibe-santa/
        SKILL.md
        references/
          build-and-review.md
          prompt-library.md
```

## Refine with Claude

Use the [Refine from real feedback prompt](../vibe-santa/references/prompt-library.md#refine-from-real-feedback) and ask for only the files or steps affected by the feedback. When Claude proposes an interactive demonstration, check it with sample inputs before sharing, and request an editable handover rather than relying solely on the preview. Publishing a demo or giving someone access is a separate decision that requires permission.

After each approved change, rerun the same fictional acceptance cases and add a regression case for any newly discovered issue. Record results as pass, fail or not run. Never share secrets or use recipient data unless its owner has authorised that use.

Platform references: [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude), [Create custom Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills), [Claude Code FAQ](https://support.claude.com/en/articles/14554922-claude-code-user-faq).
