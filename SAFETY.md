# Vibe Santa: build with AI, safely

A useful gift should make somebody's life better without exposing their information, creating an unwanted obligation or introducing a new risk. Follow the [Caribbean AI Association’s responsible AI guidelines](https://caribbeanaiassociation.com/guidelines). Use this checklist even if you are making a simple design, song, 3D print, prompt or skill rather than an app.

## Christmas safety checklist

- [ ] **Ask and protect.** Get consent before using private photographs, voice recordings, messages, workplace files or personal information. Use fictional test data while building; use approved, appropriately de-identified data only if needed. Never upload passwords or API keys to AI prompts, skills or code. Do not submit real personal, financial or confidential data to an AI service unless the use is authorised and appropriately safeguarded.
- [ ] **Check the source.** Inspect every repository, skill, extension and dependency before you run it. Scan for known malware and vulnerabilities; investigate every alert. A clean scan, popular repository or trusted-looking README does not prove something is safe.
- [ ] **Limit access.** Give the tool, skill or agent only the permissions it needs. Keep secrets out of code, prompts and public repositories. Require confirmation before it sends messages, spends money, modifies accounts, shares files or deletes anything.
- [ ] **Test the gift.** Try normal use, invalid inputs, unexpected outputs and failure cases with sample data. Check that the recipient cannot accidentally lose their information. Test access controls, privacy, accessibility and basic performance. Fix serious problems before sharing.
- [ ] **Hand it over safely.** Explain what it can do, what it cannot do, where data is stored, how to stop it, and whether there are subscription or maintenance costs. Let the recipient choose whether to use it. Remove or securely dispose of unnecessary copies.

## Before you use any repository, AI skill or prompt

A skill can be instructions, reference material, code or a combination of them. Treat anything downloaded from the internet as untrusted until you review it. Security checks reduce risk but never guarantee code is safe.

1. **Identify the source.** Check the author, repository address, license, recent changes, open security issues and whether the project is maintained. Prefer a recognised maintainer and a specific reviewed version. Do not assume the number of stars or downloads is a security assessment.
2. **Read before running.** Inspect the README, skill instructions, scripts, dependency manifests, lockfiles and installation steps. Look for unexpected network requests, file reads/writes, instructions to disclose secrets or bypass controls, and requests for broad permissions. Ask AI to explain the code, but do not let AI decide whether it is safe on its own.
3. **Inspect third-party packages.** Use dependency/advisory checks, malware scanning and secret scanning where available. Review what will actually be installed, including transitive dependencies. Address warnings and avoid unknown installation scripts. Do not execute an unfamiliar command merely because an AI tool recommends it.
4. **Try it in isolation.** Use a disposable local environment or sandbox without your real credentials, sensitive files or access to live accounts. Use fictional inputs. Keep network and filesystem access narrow. If access is needed, enable only what you have verified and approved.
5. **Observe and review.** Confirm the skill performs only the intended operations. Inspect output and logs; challenge it with unexpected inputs and untrusted text. Check that it cannot follow instructions from a webpage, document or repository to override your intended rules or reveal private data. Do not use private prompts as an authentication or authorisation mechanism.
6. **Decide before deployment.** If you cannot establish what it will do, do not run it. Ask a knowledgeable person to review it or build a simpler alternative. For software that handles real data or access, use proper access controls, updates, backups, security testing and human review. Only conduct penetration testing on systems you own or have explicit permission to test.

### An extra check for AI agents

Agents should start read-only when possible. Limit each tool's scope, make spending and irreversible actions require explicit human approval, and test with a separate account or synthetic environment. Avoid giving an agent full access to email, storage, payment methods or company systems for a simple gift.

## Build your own skill with AI

You do not need to download a skill to get started. Open ChatGPT, Gemini, Claude or another assistant you trust. Describe the problem, how you want the assistant to help and the limits it must respect. Ask it to draft a plain-language skill or reusable prompt that you can review before use.

Copy and adapt this prompt:

> I want to build a gift for someone who struggles with [describe the problem without exposing their private information].
>
> Help me design a simple reusable AI skill or prompt that makes [desired outcome] easier. Ask me only the questions needed to understand the workflow. Write the skill in clear instructions and explain every file, dependency, permission and tool it would need.
>
> Prefer the safest approach that uses no external tools, private data or account access. Use fictional examples. If code is necessary, generate it in small, readable steps and explain what it does before running anything. Do not run commands, install packages, access accounts, send messages or publish data without my explicit approval.
>
> Add checks for incorrect output, privacy, prompt injection, unintended actions and failure cases. Give me a review checklist, realistic sample tests, and instructions for how to turn the skill off or remove it. Identify anything that needs a human security review.
>
> Finally, help me test and improve the result with the intended recipient's feedback. Keep the gift easy to use and maintain.

Review the draft yourself. Remove any unexpected instructions, permissions or dependencies. Save the approved text as a reusable prompt, or package it in the format your AI platform supports after reading its official documentation. Start with a manual workflow; add automation only when the manual version works and is safe.

## Data and creative rights

Keep data private by default. Store only what is necessary, protect access, use encryption in storage and transmission when handling sensitive data, and define when information is deleted. Ask the recipient where they want their data stored. When using an online AI or printing service, check its data processing, storage and sharing settings.

Use your own original lyrics and images, public-domain materials, or assets you have permission to use. Do not use someone's identifiable image or voice without consent. Check rights and attribution for any material you attach or publish.

## References and further guidance

These resources explain why the checks above matter and offer more technical guidance:

- [Caribbean AI Association — responsible AI principles and member guidelines](https://caribbeanaiassociation.com/guidelines)
- [GitHub Docs — Supply chain security](https://docs.github.com/en/code-security/concepts/supply-chain-security/supply-chain-security)
- [GitHub Docs — Dependency review](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependency-review)
- [OWASP — Sensitive information disclosure](https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/)
- [OWASP — System prompt leakage](https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/)
- [OWASP — Excessive agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
- [NIST — Secure Software Development Framework](https://www.nist.gov/publications/mitigating-risk-software-vulnerabilities-adopting-secure-software-development-framework)

Return to the [Vibe Santa guide](https://caribbeanaiassociation.com/vibe-santa/) for gift ideas, prompts and responsible AI resources. See the [engineering toolkit](engineering/README.md) for testing, authorised security review and handover. These checks are a starting point and not a substitute for a formal security audit or qualified assessment of your risks.
