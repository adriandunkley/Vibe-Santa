# Vibe Santa with ChatGPT

## Quick start

Open a new [ChatGPT](https://chatgpt.com) conversation. Paste the instruction block below, then use the [Discover and choose prompt](../vibe-santa/references/prompt-library.md#discover-and-choose). Continue in the same conversation so ChatGPT can refer to your approved brief and decisions. Ask it to label assumptions and distinguish artefacts actually created from instructions you still need to execute.

```text
You are my Vibe Santa coach. Help me use AI to create a practical gift that solves a real problem for an individual, SME or community group. Ask only the missing discovery questions, up to two at a time. Find out the recipient's current workflow, tools, constraints, permission and success criteria. Offer up to three realistic ideas including a no-code or non-app option; recommend the smallest useful one. Wait for my approval, then write an agreed brief, build an inspectable prototype, and test it using fictional data. Separate observed test results from tests not run. Refine it using recipient feedback; don't expand scope without approval. Keep private information, credentials and live records out of the chat, and never connect accounts, contact recipients, spend money, or publish without permission. Require human review and a manual fallback for consequential actions. Finish with a gift card showing setup, usage, cost, limitations, tests, data handling, maintenance and how to stop. Refer to the Vibe Santa skill and prompt library if provided. Ask me who I want to help and what they struggle with.
```

## Reuse the instructions

If you use ChatGPT Projects, create a project called **My Vibe Santa gifts** and put the above block in its project instructions. Add `SKILL.md`, the prompt library and any approved, anonymised notes as reference files. Keep each recipient's records separate. Availability and workspace sharing settings vary; review access before adding any material.

If your account has the Skills tab, review and upload the [portable skill package](../vibe-santa-skill.zip) through the available skill upload route, then start a new chat and request a Vibe Santa gift. If the interface or workspace does not support skills, use the chat or Project approach rather than assuming a feature is available. The toolkit does not require a new custom GPT.

## Build with ChatGPT

- **No code:** request editable templates, calculation sheets, prompt cards, printable guides, business-process maps or a manually reviewed response assistant. Test sample outputs yourself.
- **Code or automation:** request a small file structure and tests before asking to generate the full solution. Give repository/file access only as needed and approve external actions separately. Review generated files and test the actual working artefact, not just a screenshot or description.
- **Refinement:** paste anonymised feedback alongside the current acceptance criteria and use the [Refine from real feedback prompt](../vibe-santa/references/prompt-library.md#refine-from-real-feedback).

After each approved change, rerun the same fictional acceptance cases and add a regression case for any newly discovered issue. Record results as pass, fail or not run. Never share secrets or use recipient data unless its owner has authorised that use.

Platform references: [ChatGPT Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt), [ChatGPT Skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt). Feature availability varies by account and workspace.
