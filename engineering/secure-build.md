# Secure software development

**Vibe Santa · Created by Adrian Dunkley**

## 1. Agree on what the gift should do

Write a one-page specification with the recipient before choosing a platform. If a template or spreadsheet solves the problem, do not build a complicated app.

Copy this brief:

```text
Recipient (role, no private identifying details):
Problem in their words:
Current process:
Desired outcome (one measurable change):
Who will use this solution:
User devices, connectivity and accessibility needs:
In scope (maximum three important capabilities):
Out of scope:
Inputs and outputs:
Data needed, owner and permission:
Budget for building and monthly operation:
Technical owner after handover:
Success criteria and test examples:
What happens if AI is wrong or unavailable:
```

**Example:** A small craft business spends time writing stock descriptions. The gift is a spreadsheet and a reusable AI prompt that turns approved product details into a draft description. The owner edits and approves each draft. It does not publish listings, make claims about products or receive customer records.

Draw the workflow:

```text
User -> approved/synthetic input -> validation -> local rules or AI
     -> validation and human approval -> usable output -> handoff
```

If a critical step cannot be tested or there is no clear owner, reduce scope.

## 2. Plan privacy and threats

### Data inventory

| Data field or category | Purpose | Who can see it? | Where is it stored/processed? | Retention/deletion |
| --- | --- | --- | --- | --- |
| Example product name | Draft description | Shop owner | Approved spreadsheet | Owner deletes when no longer needed |
| [Your field] | | | | |

- Start with synthetic examples. Ask permission before handling any real information.
- Collect only what is necessary. Remove unnecessary identifiers from inputs.
- Explain the purpose, costs, AI provider, access and deletion process.
- Check whether the recipient's chosen AI account and service terms permit the data and task. Never paste client records, confidential documents, private customer details, API keys or passwords into a public chat.
- Do not assume that every AI service or tier has the same retention or model training settings; inspect the provider's current settings and contract.
- Do not use real people, personal documents, photos or voice without informed permission.

### Simple threat model

List assets (data, accounts, money and service availability), possible failures and controls. Walk through the solution from input to output with the recipient.

| Asset / threat | Potential harm | Control and evidence | Residual risk / owner |
| --- | --- | --- | --- |
| Account accessed by someone else | Private drafts exposed | Owner-controlled account, MFA where available, least-privilege permissions; verify using a separate test account | Owner reviews access |
| AI generates an untrue product claim | Misleading customer | Approved source facts only, output review and manual publication; test doubtful fact | Owner must review drafts |
| User data or API key leaks | Privacy loss, unexpected cost | Server-side secrets, redacted logs, restricted access; verify repository/build output | Maintainer rotates credentials |
| AI or network unavailable | Work stops | Manual fallback and clear error; simulate outage | Recipient knows fallback |
| [Your threat] | | | |

A higher-risk use case requires stronger controls and expertise. Consider whether the feature is worth building at all.

## 3. Build the smallest reliable solution

- Use supported languages, tools and dependencies. Prefer established framework libraries; do not write your own password storage or encryption.
- Keep business logic separate from user interface, AI prompts and integration code. Use readable names and short functions.
- Put code and prompts under version control. Use small commits with clear messages, review changes and keep the previous working version.
- Keep a dependency manifest and lockfile where your ecosystem supports them. Review packages, their origin, licence and maintenance before adding them. Scan dependencies and fix or assess findings rather than blindly running suggested commands.
- Separate development, test and release environments. Do not test on live recipient systems or rely on real customer data.
- Use configuration for environment-specific URLs and limits. Keep a safe configuration example with placeholders.
- Review AI-written code as if it came from an unfamiliar contributor: understand changes, check official documentation, run tests and remove unnecessary permissions or dependencies.
- For money, quantities, dates and other values that can be calculated deterministically, prefer tested calculations to free-text AI guesses.

### Protect accounts, secrets and inputs

Use the OWASP [Application Security Verification Standard](https://asvs.owasp.org/) as a reference for applicable web requirements.

| Control | Practical implementation |
| --- | --- |
| Authentication | Use maintained identity services/libraries. Avoid adding accounts if a private local tool is enough. Enable MFA where supported. |
| Authorisation | Check access on the server for each protected operation and record. Hiding a menu in a browser is not access control. Default to deny and grant only required permissions. |
| Secrets | Put API keys and passwords in the hosting platform's secret manager or other protected server-side storage. Do not include them in client bundles, public repos, AI prompts or logs. Rotate a key if exposed. |
| Inputs | Validate expected data types, length, range and format on the server. For database queries use parameterised queries or a safe framework interface. |
| Outputs | Encode untrusted output for its destination. Do not render untrusted HTML or execute AI-generated commands. Validate structured output against a schema. |
| Files | Avoid uploads unless the recipient needs them. If needed, restrict allowed types and sizes, store outside executable/public paths and review operational risks. |
| Transport | Use HTTPS for web services, including APIs. Use the framework's recommended secure session settings. |
| Abuse prevention | Limit requests, input length, file size, model usage and expenditure. Require manual approval for external effects. |
| Logging | Record appropriate operational errors and security-relevant events without passwords, tokens, confidential text or unnecessary personal data. Set retention. |
| Recovery | Maintain versioned releases and appropriate backups. Test restoration using non-production data. Revoke access when no longer needed. |

Helpful references: OWASP [Input Validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) and [Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html).

## 4. Add AI-specific safeguards

An LLM is useful for assisting people, but its response is not proof that a statement is correct or an action is authorised. Use the [OWASP 2025 Top 10 for LLMs and GenAI Apps](https://genai.owasp.org/llm-top-10/) for risk identification.

- Treat documents, user text, websites, tool outputs and model responses as untrusted data; they may contain misleading instructions.
- Keep the system's task instructions explicit. Never rely on hidden prompt text as a security boundary or for storing secrets.
- Use narrow tools and least-privilege API scopes. Do not give an AI agent unrestricted file, shell, email, payment or administrator access.
- Constrain outputs to a documented schema (such as fields in a spreadsheet); validate content before display or use.
- Keep potentially irreversible actions disabled by default. Require explicit recipient approval for sending, publishing, purchasing, deleting or changing records.
- Ground important answers in approved source material. Show uncertainty and provide an ordinary manual workflow when the model cannot answer.
- Set limits on cost, execution time and number of tool calls. Display failures plainly instead of inventing success.
- Test wrong answers, missing inputs, out-of-scope instructions, unauthorised actions and handling of fake sensitive data. Retest whenever a model, prompt, tool or permission changes.
- A gift does not need AI to act autonomously. A controlled draft, checklist or suggestion may be safer and more useful.

## 5. Review before packaging

- [ ] Recipient confirms that the proposed gift solves a real problem.
- [ ] Data use and access are understood; test data are synthetic or approved.
- [ ] Threats and controls are recorded.
- [ ] Every permission and integration has a reason and an owner.
- [ ] Code, prompts and configuration are reviewed; secrets are not committed.
- [ ] Licensing and third-party costs are documented.
- [ ] The team can revert or turn off the solution.
- [ ] Follow the [testing and release guide](testing-and-release.md) and conduct an appropriately scoped [authorised security review](authorized-security-review.md).
- [ ] The recipient receives the [handover document](handoff-template.md).

## Standards behind this guide

- NIST SP 800-218, [Secure Software Development Framework v1.1](https://csrc.nist.gov/pubs/sp/800/218/final): integrates security practices into a software lifecycle.
- NIST [SSDF publications](https://csrc.nist.gov/Projects/ssdf/publications), including SP 800-218A: additional guidance for generative AI and foundation models.
- OWASP [ASVS](https://asvs.owasp.org/) and [GenAI Security Project](https://genai.owasp.org/llm-top-10/): technical requirements and AI security risks.

These Vibe Santa practices are a starting point, not a certification against those standards.
