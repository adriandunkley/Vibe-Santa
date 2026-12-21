# Test it before giving it away

**Vibe Santa · Created by Adrian Dunkley**

Testing means gathering evidence that the gift does what the recipient needs, handles predictable mistakes and behaves safely when something fails. Record what you did, not what you hope will work.

## 1. Define acceptance criteria

For each user need, state an observable outcome and how you will check it. Use sample inputs with known results.

| ID | User need | Acceptance criterion | Test data | Expected result |
| --- | --- | --- | --- | --- |
| AC-01 | Shop owner drafts a description | Given an approved product brief, the tool produces an editable draft using only supplied claims | Fictional product name, size and materials | Output uses all approved facts and adds no unsupported claims |
| AC-02 | Owner controls publication | The tool never publishes without manual action | Synthetic draft | Draft remains private; owner must copy it or approve publication |
| AC-03 | Owner notices missing facts | The tool asks for missing essential attributes rather than guessing | Product with no size | Clear request for size |
| AC-04 | Process continues during outage | The owner can use a fallback template | Model disabled in test environment | Tool reports AI unavailable and offers manual steps |

Replace these examples with your own acceptance criteria. Agree on cost, quality, time and accessibility with the actual recipient.

## 2. Prepare a test plan

| Test type | What to check | Suitable evidence |
| --- | --- | --- |
| Unit | Calculations, validation, permissions and transformations in isolation | Automated test results or documented expected/actual values |
| Integration | AI and API connections, webhooks, data storage and output formatting | Sandbox logs with sensitive values removed |
| End-to-end | A user completes the main workflow | Test recording or checklist on supported devices |
| Boundary and negative | Empty fields, long inputs, unexpected data, offline operation and denied permissions | Meaningful errors; no data corruption |
| AI evaluation | Accuracy, uncertainty, source use, privacy, inappropriate/out-of-scope requests, repeated outputs | Labelled synthetic examples reviewed by a person |
| Security | Access checks, secrets, dependency findings and safe responses to unexpected inputs | [Authorised security review](authorized-security-review.md) report |
| Accessibility | Keyboard access, labels, text scaling, colour contrast, mobile readability and reduced motion | Manual checks and automated accessibility report |
| Recipient acceptance | Real user can understand, operate, stop and maintain the gift | Sign-off or written feedback |

For non-code gifts, run the same logic with a checklist: can the recipient follow the instructions, use sample inputs, verify an output and correct an error?

### Copyable test record

```text
Test ID:
Date, tester and environment:
Version (code/prompt/model):
Requirement ID:
Preconditions and synthetic input:
Expected result:
Actual result:
Pass / fail / blocked / not run:
Evidence location (no personal data or secrets):
Defect ID, owner and priority:
Retest result:
```

## 3. Test with representative examples

- Normal cases: typical recipient tasks and common input formats.
- Edge cases: zero values, blank inputs, extra spaces, duplicate records, unfamiliar words and maximum allowed values.
- Failures: disconnect the sandbox API, simulate denied access, exceed a test cost limit or return an invalid model response.
- Recovery: confirm data are not duplicated or lost after retrying. Check the manual fallback and previous version.
- AI: compare output against an independently prepared answer set. Check facts, names, totals, culturally relevant language and unsupported claims. Repeat cases to detect variability. Do not use one successful demo as proof of reliability.
- Accessibility: try a keyboard with no mouse, mobile device or narrow viewport, and larger text. Verify focus stays visible, controls have useful labels, errors can be understood and visual cues are not based on colour alone. Use [WCAG 2.2's quick reference](https://www.w3.org/WAI/WCAG22/quickref/) for further evaluation.

Keep the evaluation set and its expected results separately from the examples you supply to the AI while developing. Record model changes and rerun relevant cases.

## 4. Release gates

**Stop the release** if a serious security issue remains, the intended use fails, secrets are exposed, permissions are unclear, recipient data lack consent, or an unsafe action is not controlled.

- [ ] All must-have acceptance criteria passed at the agreed quality level.
- [ ] Critical and high-risk defects fixed or the release withheld; other limitations disclosed and accepted.
- [ ] No live credentials in source, browser output, screenshots, fixtures or logs.
- [ ] Dependency and security findings reviewed. Applicable [OWASP ASVS](https://asvs.owasp.org/) controls assessed.
- [ ] Synthetic-data checks for privacy, AI hallucination, boundary cases and manual approval passed.
- [ ] Mobile, keyboard and accessibility tests performed.
- [ ] Backup/restoration or rollback tested when relevant.
- [ ] Operational cost and limits confirmed.
- [ ] Recipient owns appropriate accounts, permissions and documentation.
- [ ] Release evidence attached to the [handover](handoff-template.md).

### Release record

```text
Solution and version:
Release date:
Owner/maintainer:
Repository or documentation link:
Environment:
Acceptance summary (passed / failed / blocked / not run):
Security review date and outstanding items:
Remaining known limitations:
Approval (builder + recipient):
Rollback steps / previous version:
Next review date:
```

## 5. After release

Start with a small pilot. Monitor relevant errors and costs without collecting unnecessary personal information. Provide a way to report problems and pause AI features. Review feedback with the recipient, fix and retest defects, then update the handover record. Keep a known working version available.

References: [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final), [OWASP Web Security Testing Guide](https://wstg.owasp.org/) and [W3C WCAG 2.2](https://www.w3.org/WAI/WCAG22/quickref/).
