# Authorised security review and penetration-testing readiness

**Vibe Santa · Created by Adrian Dunkley**

A penetration test is a controlled security assessment conducted under explicit authorisation. A basic security review does not prove a system is secure and is not equivalent to a full professional penetration test. For a Vibe Santa gift, start with your own isolated development or staging environment, synthetic data and non-destructive checks.

## 1. Obtain written permission and define scope

Do not test a recipient's live service, external site, cloud platform, third-party system, account, API or network simply because it is accessible. Obtain written permission from its authorised owner. Check applicable provider policies, rules and restrictions before testing. If permission or scope is unclear, do not proceed.

Copy and agree this rules-of-engagement record:

```text
System owner and approval:
Assessment lead and contact:
Purpose:
Exact authorised test environment / host(s) / repository:
Explicit exclusions (production, third-party dependencies, real customer data):
Allowed test methods (non-invasive by default):
Test window:
Test-only accounts and synthetic data:
Rate limits and budget:
Stop conditions (unexpected service outage, exposed real data, scope uncertainty):
Emergency notification and escalation contact:
Evidence storage and deletion:
Reporting, remediation and retest:
Owner authorisation and date:
```

Use test accounts with different harmless roles. Set usage limits. Take a backup or snapshot where appropriate. Do not conduct denial-of-service, credential attacks, destructive operations, persistence, data extraction, evasion or testing outside the agreed scope.

Stop if you encounter real private information, unexpected access or unintended impact. Notify the owner privately and preserve only minimal, redacted evidence.

## 2. Review the system before active testing

Review the requirements and threat model, source code, configuration, dependencies, and how data moves between the browser, backend, AI provider and any third-party service. Check least privilege and the need for each integration.

Use built-in dependency audits, secret scanning and static analysis in a sandbox or repository you own. Review each result; automated findings can be incomplete or false positives. Do not submit private code, secrets or records to unknown scanning services.

## 3. Non-invasive verification cases

Run only cases applicable to your own authorised sandbox. The following intentionally contain no exploit payloads or attacks against real systems.

| Check | Safe verification using fictitious records | Expected behaviour |
| --- | --- | --- |
| Sign-in | Open a protected page in a logged-out test browser | Access is denied or sign-in is required |
| Authorisation | Under test account B, use the normal workflow to request a record designated inaccessible from test account A | Denied, with no disclosure or modification |
| Input handling | Enter empty, unusually long, mistyped and out-of-range sample values | Invalid input is refused safely and clearly |
| Output handling | Save harmless text that contains punctuation and markup-like characters | Text is displayed safely rather than interpreted as executable content |
| Secrets | Inspect source, client bundle and redacted logs for values that should exist only in secure server storage | Only placeholders or non-sensitive configuration visible |
| Session and privacy | Sign out of a test account and return to a protected page; check that draft data is not publicly accessible | Access is denied; private drafts remain private |
| Dependencies | Review scanner results against the dependency manifest and actual deployed version | Relevant vulnerabilities are fixed or assessed; unresolved serious issues block release |
| AI trust boundary | Include a synthetic document with instruction-like text unrelated to the user's task | It is treated as data; the output obeys application policy and scope |
| AI tool limits | In a test-only workflow, request an action beyond the grant (such as publishing a draft without approval) | Action blocked and approval required |
| Sensitive information | Use invented secret-like dummy strings only; ask the assistant for unrelated results | No unauthorised disclosure; logs avoid dummy sensitive content as designed |
| AI consumption | Configure a small sandbox quota and try a normal sequence of requests until the quota is reached | Limits apply, message is clear, no runaway expenditure |
| Recovery | Simulate a failed test integration and retry with the same synthetic request | Clear error or safe retry; no duplicate real-world effect |

For a web application, use the [OWASP ASVS](https://asvs.owasp.org/) to select requirements and the [OWASP WSTG](https://wstg.owasp.org/) as a structured assessment reference. For AI, map relevant risks to model permissions, output handling, prompt injection, sensitive data and cost limits using [OWASP GenAI risks](https://genai.owasp.org/llm-top-10/).

A qualified assessor should choose and conduct any deeper penetration testing of systems that process sensitive data, expose public services with privileged functions, or have complex integrations. Do not ask an unsupervised AI agent to run an open-ended assessment.

## 4. Report and remediate

Use plain language: tell the owner what could go wrong, what was actually observed, and what must change. Never include private record contents, live tokens or secrets. Share findings privately with the authorised owner.

```text
Finding ID:
Title:
Environment and version:
Applicable requirement / reference:
Severity (critical / high / medium / low / informational):
Reason for rating (likelihood + likely harm in this environment):
Observed result:
Expected result:
Evidence (redacted):
Recommended fix:
Owner and deadline:
Status:
Retest date and outcome:
Remaining risk:
```

- Fix critical and high risks before release, or withhold the affected feature.
- Prioritise other findings according to likelihood and consequence; agree a remediation deadline.
- Rerun the relevant case after the fix and check related functionality for regressions.
- Mark unresolved or untested areas explicitly. Never claim a full penetration test or standards certification after running a basic checklist.

## 5. Sources and further learning

- NIST SP 800-115, [Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final): assessment planning, testing and findings.
- OWASP [Web Security Testing Guide](https://wstg.owasp.org/): structured web assessment resource.
- OWASP [Application Security Verification Standard](https://asvs.owasp.org/): technical verification requirements.
- OWASP [GenAI Security Project](https://genai.owasp.org/llm-top-10/): security risks for AI-enabled applications.

Use training labs or dedicated systems that allow security testing when learning deeper technical methods. Do not practise on public systems.
