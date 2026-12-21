# Build and review a Vibe Santa gift

Use this reference when a gift contains a script, automation, application, database, integration or generated software. Adjust rigour to the risk. A simple spreadsheet does not need a server security stack; a public application with accounts needs more care.

## Plan before coding

- Write a short problem statement, a non-goal, acceptance criteria and data-flow sketch.
- Choose the simplest reversible architecture; prefer existing tools or local processing where suitable.
- Start a clean repository or dedicated branch. Read existing conventions and keep source, lockfile, tests, sample configuration and README. Use synthetic test records. Do not commit secrets or personal data; use environment variables or a secret manager.
- Define who owns and can access each data field, where it is stored, how long it is kept, and how it can be deleted. Default to no collection of personal data.
- If using an AI service, identify the model/provider, applicable data terms, cost limits, fallback, and who approves actions. Confirm official documentation before choosing integrations.

## Build in checkpoints

1. Implement the smallest end-to-end flow. Use explicit input validation, sensible defaults, output encoding, access checks on the server if relevant, and clear errors. Keep business rules separate from model suggestions.
2. Add tests for acceptance criteria and edge cases. Check permissions, unexpected input and failure recovery. Review each dependency and its licence; remove unused dependencies.
3. For an AI feature, constrain the model's access to approved data/tools. Validate structured model output; keep actions previewed or human-approved; don't put secrets in prompts. Treat uploaded files, websites, and model-generated instructions as untrusted. Set safe timeouts and usage budgets.
4. Use accessible controls, clear labels, mobile-friendly layouts and usable error messages. Verify keyboard access where a GUI exists. Offer a manual path if AI is unavailable.
5. Document installation and uninstall instructions, configuration, sample data, responsible person, updates and backup/recovery if the gift stores data. Don't expose a public service until the owner agrees to its hosting, cost and data handling.

## Minimum evidence before release

| Check | Evidence to capture |
|---|---|
| Intended use | Normal-path acceptance results |
| Incorrect data | Empty, invalid, extreme and contradictory input results |
| Access and privacy | Role access review, no secrets in repository or logs, dummy-data test |
| Resilience | AI/network unavailable, timeouts, errors and manual fallback |
| Security | Relevant dependency scan, configuration review, access verification; authorised testing only |
| Human use | Recipient trial, accessibility check and documented feedback |
| Handoff | Reproducible setup, editable files, limitations and maintainer |

For software security, run only authorised checks in a local or explicitly scoped environment. Do not probe an organisation's systems without written authorisation. A vulnerability scanner, AI review or passing automated tests alone is not proof of security. Findings with critical impact or missing permission block release.

## Further reading

- [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [W3C Web Content Accessibility Guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/)

Use relevant guidance, tailored to the solution and release risk. Refer to the repository's main security and testing guides where available.
