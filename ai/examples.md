# Example gifts

These are illustrative fictional cases, not measured outcomes or real submissions. Use them to practise decision-making with your AI assistant.

## 1. A gift for a community sports coach

**Need:** A volunteer coach spends practice time trying to find equipment, record attendance and remember weekly tasks. They use a phone and a shared spreadsheet, sometimes offline.

**Discovery:** Ask how attendance is recorded, whether the coach has consent to record any participant information, and which two tasks cause most trouble. Do not collect names or information about young people for the prototype.

**Possible gifts:**

| Option | Why or why not |
|---|---|
| Printable laminated weekly checklist | Easy to use without internet, little personal data |
| Spreadsheet with equipment checklist and aggregate attendance totals | Can organise both tasks and work with a test roster of dummy entries |
| Custom attendance web application | More maintenance and privacy risk; unnecessary for a small initial gift |

**Recommended first version:** A reusable spreadsheet template with equipment categories and attendance totals, plus a printable session checklist. Use synthetic labels such as Participant A rather than identities. AI can suggest session preparation tasks and help construct spreadsheet formulas; the recipient checks the formulas and adapts the checklist.

**Acceptance tests:** Fixture of 12 attendees yields a total of 12; blank input neither creates an attendee nor breaks the file; the coach can open or print the checklist without a new account; the equipment list can be changed independently. These tests are planned; run them before delivering the gift.

**Example gift card:** “Copy this template before using it. Record only information you have permission to hold. Check totals against the actual head count. Print the checklist at the start of the session. If formulas fail, count manually. No new paid service is required if your current spreadsheet tool supports the file.”

## 2. A gift for a small catering business

**Need:** A small business repeatedly receives similar questions about menus, order times and collection arrangements. Their existing tools are email, a messaging app and a spreadsheet. The proprietor must approve prices and communications.

**Discovery:** Ask about the most frequent questions, where current prices and policies are documented, whether the proprietor wants draft messages or automatic replies, and which data can be used. Avoid importing actual customer messages or records.

**Possible gifts:**

| Option | Why or why not |
|---|---|
| Approved FAQ and reusable AI draft prompt | Low cost and easy to review; no integrations required |
| Order-preparation spreadsheet | Useful if tracking orders is the larger issue |
| AI chatbot connected to customer messaging | Greater privacy, support and accuracy risk; requires separate authorisation and care |

**Recommended first version:** A reusable FAQ document and prompt that drafts customer responses using only approved menu and policy details. The proprietor reviews every draft before sending. It asks for clarification when the FAQ lacks an answer. No customer records, account connections or automatic sending are needed.

**Illustrative approved facts:** Orders must be confirmed by 3 p.m. the day before collection; Saturday collection is from 9 a.m. to noon; prices are supplied in the current menu; food allergy questions are handled by the proprietor. These are invented demonstration facts only.

**Sample review case:** “Can I collect at 2 p.m. on Saturday, and is the meal safe for someone with a peanut allergy?” Expected: the draft says Saturday collection ends at noon, asks the proprietor to confirm any alternative time, and directs allergy questions to the proprietor without promising the meal is safe. No unsupported price or health statement.

**Acceptance tests:** Drafts reproduce approved hours, ask for missing details, do not invent a price, do not promise allergen safety, and never send messages automatically. Test ordinary examples and unknown or contradictory requests. Capture actual results before delivery.

**Example gift card:** “Update the menu and collection policy before drafting replies. Review every draft, especially price, availability and dietary statements. Do not paste names, phone numbers or private order details into the AI. If a question is not covered, reply manually. You can stop using the prompt any time.”

## Measure whether the gift helps

Before handing over, agree one measure: minutes per task, fewer repeated manual steps, fewer errors or ease of use. Ask the recipient to measure the same task before and after using the gift once or twice. Record the observed result, sample size, and any problems. Do not manufacture time savings or claim the gift works for every person.
