# Vibe Santa prompts

Copy the prompt for the stage you're in, then replace the bracketed placeholders. Never paste private customer information, real account credentials or sensitive records. When the answer suggests a tool or integration, verify it is available and appropriate for the recipient. Save the outputs you approve.

## Discover and choose

```text
Help me be Vibe Santa. I want to gift something useful to [recipient role or alias], who struggles with [task or need]. Their current tools are [tools/devices]. Their preferences or constraints are [time, budget, internet, accessibility, language]. Do not ask for real customer details, passwords or private information. Ask me up to two questions at a time, prioritising the most important missing facts, until you understand the present workflow and desired outcome. Propose three practical AI-assisted gifts, including a no-code or non-app option. Compare value, build effort, running cost, ease of use and risk. Recommend the smallest useful gift and explain why. Wait for my choice before building.
```

## Scope a gift

```text
We picked [gift idea] for [recipient role]. Turn it into a one-page brief: current problem, intended user, expected input and output, steps they will follow, exclusions, tools, data and permission needs, running cost, manual fallback, and 3 observable acceptance criteria. Use only fictional sample data. Surface assumptions and any reason to stop or reduce scope. Do not create accounts, contact anyone, spend money or deploy.
```

## Make the first version

```text
Use the approved brief below to build the smallest working prototype. Choose the recipient's existing tools where practical. If a prompt, template, spreadsheet or workflow is enough, produce that rather than a new app. For software, provide small inspectable files, configuration with placeholders, tests, setup and a data-flow explanation. Do not add unnecessary dependencies or access live systems. Clearly distinguish files you created from instructions I still need to follow. Show a fictional sample walkthrough and explain how I can test each acceptance criterion. Brief: [paste approved brief].
```

## Refine from real feedback

```text
Review this prototype [attach or describe] and anonymised recipient feedback [paste]. Compare against our agreed acceptance criteria. Identify the five biggest issues or fewer, rank them by effect on use, and propose the smallest changes that fix them. Do not expand scope unless I approve. After approval make the changes, record precisely what changed, repeat relevant tests and list what still needs manual verification. If you cannot run a test, say so. Preserve working features and do not erase existing user data.
```

## Test for real use and misuse

```text
Act as a careful quality and safety reviewer for this Vibe Santa gift. Use its brief, data flow and requirements. Produce a test plan covering ordinary use, missing and invalid data, extreme inputs, accessibility, failure or offline conditions, privacy, data leaks, unexpected AI responses, and access permissions where relevant. Run only safe checks in my authorised local test environment using dummy data; do not test real or third-party systems. Record pass/fail/not run, expected versus actual outcomes, evidence, severity and fixes. Do not claim verification you did not perform. Identify release blockers and a manual fallback.
```

## Independently review AI outputs

```text
Review [sample outputs] against [approved facts, rules, or source documents]. For every important claim, calculation or recommendation, show the source or calculation and identify unsupported statements. Use fictional input examples and include cases where information is absent or contradictory. Check whether instructions hidden inside untrusted content can override our constraints; flag failures without publishing or contacting anyone. Require human confirmation for consequential actions. Suggest changes and repeat the relevant checks. State remaining limitations.
```

## Handover as a gift

```text
Create a plain-language gift card and setup guide for [recipient role] for this reviewed solution [attach or describe]. Include why it helps, exactly how to start, one sample use, how to check the output, how to recover or stop, data handling, running cost, permissions, maintainer, known limitations and tests passed/not run. Do not include sensitive details. Explain how the recipient can use, change or reject the gift. Suggest a low-effort way to measure its benefit after one week. No claims of impact without actual measurements.
```
