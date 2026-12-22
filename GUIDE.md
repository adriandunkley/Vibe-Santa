# Run your own Vibe Santa

Vibe Santa is a way to give an individual or a small business a useful solution built with AI. You can run it on your own, as a family, in a workplace, in a school with adult supervision, or through a community group. The person receiving the gift should decide what they need and whether to use the result.

Before building, read the [Christmas safety checklist](SAFETY.md). Review any repository or AI skill before using it, or [build your own skill with AI](SAFETY.md#build-your-own-skill-with-ai). Need inspiration? Browse [120 gift ideas and prompt starters](AI-GIFT-IDEAS.md).

## 1. Set up your event

Choose an organiser, a delivery date and the people you want to help. Decide how many wishes you can realistically complete. Agree on the available time and money; a gift that has ongoing costs is not free for its recipient. Set a simple rule: a creator should deliver one useful, testable outcome, not an ambitious platform that the recipient cannot maintain.

For a group, assign four duties: an organiser to receive wishes and match them to builders, creators to design the gifts, reviewers to test them and a recipient liaison to support handover. In a solo event, one person can fulfil several duties, but ask someone else to review any code or sensitive workflow where possible.

Example format: one evening to collect wishes and scope gifts, a weekend to prototype, a review session to test and a gift session to hand over. Adjust the schedule rather than rushing unsafe or incomplete work.

## 2. Collect wishes

Use a short form, a conversation or a printed Santa scroll. Ask for the task or problem rather than a specified technology. A person may think they want an app when a template or better process would solve the problem.

### Wish template

```text
Wish title:
Who will benefit? (use a role or description, not someone else's personal details):
What task or problem do they face?
How do they do it today?
What would a useful result look like?
How will we know it works?
Available tools, skills, budget and time:
Data we can use with permission:
Data we must not use:
Recipient contact/consent arrangements (keep private):
```

Keep the wishlist private by default. An organiser may share only a short, anonymised wish title with the creator unless the recipient agrees to more. Do not promise a gift for every wish. Confirm selection and scope with the recipient before you build.

## 3. Match and scope gifts

Select a wish that fits the creator's skills and time. Then use the [Vibe Santa skill and prompt resources](ai/) to ask an AI assistant to help clarify the underlying problem, suggest a few possible solution types, and compare them on usefulness, effort, costs, accessibility, data sensitivity and maintenance. Do not build anything until you agree on the result and check possible risks.

Pick one deliverable: a reusable prompt workflow, a document generator, a spreadsheet, a checklist assistant, a lightweight automation, a dashboard, a simple website or another practical tool. If a conventional solution will solve the problem better, use it; do not force AI into every component.

Write two or three acceptance criteria before prototyping. For example, a shop's weekly stock gift should accept the approved stock list, calculate totals correctly on three known examples, and show an understandable warning for missing values. Ask the recipient to approve these criteria.

## 4. Build with AI

Choose any suitable AI platform, not just a coding assistant. Copy the prompt below and replace the brackets. The toolkit includes dedicated resources in the [AI directory](ai/), including the canonical skill and platform-adapted versions. Treat AI-generated outputs as drafts to inspect and test.

```text
You are my Vibe Santa co-creator. Help me give a useful AI-powered solution to [recipient type].
Their problem is [task and present process]. Success means [observable outcome].
My time, budget, skills, devices and tools are [constraints]. Use fictional, de-identified or otherwise authorised data only.
Ask me the essential questions before proposing a build. Compare at least three possible gifts, including a no-code or non-app option. Recommend the smallest useful option and explain why. Give me a step-by-step implementation plan, acceptance tests, security and privacy checks, and a recipient handover plan. Explain ongoing costs and limitations. Do not make claims about capabilities or completed tests without evidence.
```

Start with a minimal prototype. Work in small steps, save versions, check the AI's reasoning and ask it to explain changes in language you understand. If you need software, follow the [engineering guidance](engineering/) before you deploy. Do not give an AI assistant unrestricted access to a recipient's files, accounts, live business systems or production data.

## 5. Refine and test

Try the result using supplied fictional examples first. Check the acceptance criteria, normal cases, missing values, invalid input, misleading or malicious input and expected failures. If the gift uses AI, review incorrect or fabricated outputs, prompt injection risks and whether a person can override or correct its answers. A second reviewer should inspect code, permissions, dependencies and data handling before any solution is published.

When the recipient agrees, test one representative real task in a safe environment. Ask them to demonstrate the task without your help. Record what worked and what needs fixing. Do not label a gift safe or ready because an AI says it is. Run the tests and retain evidence. See the [development and security resources](engineering/) for checklists and authorised test guidance.

## 6. Give the gift and arrange support

Package the solution with a short user guide, example inputs and outputs, access details delivered securely, installation or setup instructions, known limitations, recurring costs, and a way to revert or stop using it. Avoid sharing account credentials. Agree on who owns, maintains and can remove the solution; transfer access through the relevant platform's supported mechanism.

Recipient acceptance matters more than the number of gifts. Ask for feedback after their first use. If the gift is not ready, explain why and agree on a safer alternative rather than releasing it as finished.

Do not publish a recipient's photo, personal information, story, wish or results without their separate, explicit permission. A gift can stay private. Share the idea and lessons using fictional or authorised details if the person prefers.

## Gift record

```text
Wish title:
Creator:
Agreed result and acceptance criteria:
Deliverable and version:
Tests run and results:
Known limitations and recurring costs:
Data used and deletion/retention plan:
Recipient has control and can stop using it: yes / no
Handover date and support contact:
Sharing permission (separate from acceptance): private / approved scope
```

[Return to Vibe Santa](README.md) · [Make a wish through CAIA](https://caribbeanaiassociation.com/vibe-santa/)
