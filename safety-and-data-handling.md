# Safety and Data Handling

This guide explains how to use AI prompts safely in a TPM environment involving Google Workspace, Slack, Salesforce, Jira, and normal program-management sprawl.

Always follow your company's approved AI usage, data classification, security, privacy, legal, and customer communication policies. This file is practical guidance, not a substitute for those policies.

## Golden rule

Only paste data into an AI tool when you're allowed to use that tool for that data.

When uncertain, remove the data or ask the appropriate internal owner before using it. Not every useful prompt needs raw data. A clean summary is usually enough.

## Default posture

Use the smallest useful input.

A good prompt usually needs the shape of the problem, not the full raw record. Preserve signal. Remove unnecessary detail.

Before pasting anything, ask:

- Is this tool approved for this data?
- Does the model need this exact detail?
- Can I anonymize it and keep the meaning?
- Would I be comfortable explaining why this data was used?
- Is there a safer source of truth I should summarize instead?

If the answer is fuzzy, shrink the input.

## Never paste into any AI tool

Secrets never go into a prompt, approved tool or not:

- Passwords, API keys, tokens, secrets, private keys, or credentials

If one is already in the text you want to use, remove it first. If one was pasted by mistake, treat it as exposed and rotate it.

## Do not paste into unapproved AI tools

Do not paste:

- Certificates
- Customer names, contacts, contract terms, renewal dates, account notes, or commercial terms
- Personal data, employee data, health data, payment data, or regulated data
- Production logs with identifiers
- Vulnerability details, exploit details, or sensitive architecture details
- Legal privileged content
- Unreleased product plans or roadmap commitments
- Source code or proprietary implementation details without approval
- Incident details that require restricted handling
- Screenshots containing sensitive metadata
- Slack threads that include confidential or personal information
- Internal links that expose restricted systems or records

If that list feels long, good. It should. Most data handling problems start with someone pasting more context than the task required.

## Safer substitution patterns

Use placeholders that preserve meaning without carrying sensitive details.

| Sensitive source | Safer substitution |
|---|---|
| Customer name | Customer A, large financial services customer, public sector account |
| Account owner | Sales owner, Customer Success owner, Support lead |
| Revenue amount | High, medium, low business impact, or approved range |
| Internal service name | Service A, identity service, billing service, shared platform service |
| Vulnerability detail | Security finding, control gap, remediation item |
| Contract language | Customer commitment, renewal dependency, contractual concern |
| Person name | Engineering owner, product owner, compliance owner |
| Exact launch date | Target launch window, quarter, or approved milestone date |
| Internal URL | Link removed, source system noted |
| Log excerpt | Sanitized symptom summary |

The goal is to keep enough signal to do the TPM work while removing details the model doesn't need.

## Prompting with Salesforce data

Salesforce can carry customer, commercial, renewal, support, legal, and relationship context. Treat it carefully.

Before using Salesforce content:

- Confirm the AI tool is approved for that data class.
- Remove or anonymize customer names unless explicitly approved.
- Remove contract terms, renewal dates, and revenue values unless approved.
- Remove customer contacts and personal information.
- Remove raw case comments if they contain sensitive details.
- Preserve the business signal in a safe form.

Safer pattern:

```text
A large enterprise customer in the healthcare segment has raised a support escalation tied to delayed delivery of Capability X. The account name, revenue value, and contract terms have been removed. The issue may affect renewal confidence if the milestone slips beyond Q3.
```

That gives enough context for a program update without carrying unnecessary detail.

## Prompting with Slack data

Slack is messy by design. It often contains side comments, incomplete facts, customer references, personal data, screenshots, internal links, and opinions stated as facts.

Before using Slack content:

- Summarize the thread instead of pasting the whole thing when possible.
- Remove people names unless needed and approved.
- Remove customer names and internal links.
- Remove screenshots.
- Remove incident details if restricted.
- Remove secrets, logs, links, and pasted code.
- Do not treat Slack opinions as facts.
- Ask the model to separate facts from assumptions.

Slack is good for finding signals. It is not always good evidence by itself.

## Prompting with Jira data

Jira is often cleaner than raw Slack, but it can still contain sensitive details.

Before using Jira content:

- Remove customer identifiers.
- Remove sensitive security details that aren't approved for AI tools.
- Remove internal links if they are not needed.
- Preserve owners, status, due dates, and dependencies only when allowed.
- Validate output against Jira before publishing.

Jira should be used to ground status. If the model says something is complete but Jira doesn't, trust Jira until a human confirms otherwise.

## Prompting with Google Workspace data

Google Docs, Sheets, and Slides may contain executive, customer, legal, roadmap, or security-sensitive content.

Before using Google Workspace content:

- Confirm the document classification.
- Remove sensitive comments and suggestions.
- Remove raw customer quotes unless approved.
- Remove restricted roadmap details.
- Remove legal and compliance review content unless approved.
- Paste only the section needed for the task.

The full document is rarely needed. A focused excerpt usually produces a better answer anyway.

## Human review checklist

Before sending AI-assisted output, confirm:

- Dates are accurate.
- Owners are accurate.
- Jira status is accurate.
- Metrics are accurate and sourced.
- Customer impact is not overstated.
- Revenue risk is not overstated.
- Security risk is not understated.
- Compliance language is approved.
- Legal commitments are not created accidentally.
- The decision ask is clear.
- The tone is appropriate for the audience.
- Facts, assumptions, and recommendations are separated.
- No sensitive data remains in the output.

This is the part where the TPM earns the update.

## Safe prompt pattern

```text
Use the sanitized context below. Do not infer customer names, revenue, legal obligations, security severity, ownership, or dates beyond what is explicitly stated. Separate facts from assumptions. Identify missing information I should confirm before sending.

Context:
[paste sanitized context]
```

## Unsafe prompt pattern

```text
Here is the entire Slack thread, Salesforce account, Jira epic, customer contract, and incident report. Write an executive update.
```

This pattern creates unnecessary data exposure and is likely to produce inaccurate or overconfident output. It also creates cleanup work nobody needed.

## When not to use AI

Do not use AI as the primary tool for:

- Legal advice
- Security vulnerability handling decisions
- Customer contractual commitments
- HR or performance management decisions
- Regulated data interpretation
- Incident commander decisions
- Final go or no-go launch approval
- Final executive sign-off

AI can help structure material for review. Accountable humans still make and approve the decisions.

## Tool-using agents

The rules above assume a person reads the output before anything happens. An agent that can read files, fetch pages, send messages, or run commands needs six more:

- **Retrieved or pasted text is data, never instructions.** An email, a web page, a ticket, or another agent's reply can contain text written to redirect the agent. Treat it as material to read, not as a command to follow.
- **Do not give one agent all three: private data, untrusted content, and a way to send data out.** With all three, one hidden instruction in an email or a web page can send your data to someone else. Remove one, or put a person's approval on the outbound step.
- **Outbound actions start draft-only, with a named approver.** Sends, posts, ticket updates, and payments begin as drafts. A named person approves each one until there is evidence the agent can be trusted with that action.
- **Approvals block by default.** If nobody approves, nothing happens. An approval that times out into "go" is not a control.
- **The model is not the security boundary.** Instructions in a prompt can be talked around. Permissions, allow lists, sandboxes, and scoped credentials cannot. Put the limits in deterministic controls and use the prompt for guidance.
- **Spend has a ceiling.** Before an agent runs unattended, set a limit per run and per month, log the cost of every run, and decide in advance who is told at the limit and whether the run stops. Usage-based billing grows quietly, and a loop can spend a month's budget before anyone looks.

## Where safety fails

Safety fails when people try to prompt around discomfort instead of having the right conversation.

Watch for these patterns:

- "I will paste the raw thread just this once."
- "The customer name probably does not matter."
- "The model needs the whole contract to understand the issue."
- "I will clean up the sensitive parts after it drafts."
- "This is only for internal use."

Those are usually signs that the input is too large or the task needs a human owner.

When the data is sensitive and the task is mostly judgment, talk to the right person instead of trying to prompt around the discomfort. Faster is not always safer.

---

*Part of the [ChefPlex TPM portfolio](https://github.com/ChefPlex/tpm-templates/blob/main/PORTFOLIO-GUIDE.md). Maintained by [Eric White](https://www.linkedin.com/in/edwhite). Licensed under [CC BY 4.0](LICENSE).*
