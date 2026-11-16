## The idea

SecureAI Gateway is a control point between employees and AI models. Instead of people using AI tools freely and hoping nothing sensitive leaks, every request passes through the gateway first. It checks the message against the organization’s rules and then records what happened. Replies from the AI get the same check before the employee sees them.

- **Allow.** The request is fine and goes through.
- **Redact.** Personal data is masked, and the rest goes through.
- **Hold for review.** A person decides before anything is sent.
- **Block.** The request never reaches the model.

## The problem

AI assistants are part of everyday work, and that creates real risks.

- **Data leaks.** People paste passwords, customer details, patient information or confidential documents into AI tools without knowing where that data goes.
- **No visibility.** Leadership often can’t say which AI tools are in use, who uses them, or what was shared.
- **No proof of control.** Customers, auditors and regulators increasingly expect evidence that AI use is managed. The NIST AI Risk Management Framework, ISO/IEC 42001 and the EU AI Act ask for things like an inventory of AI systems, human oversight and records.
- **Unclear accountability.** When something goes wrong, nobody can show who approved a tool or which rules applied.

Banning AI isn’t realistic. It’s useful, and people will use it anyway. The better answer is to allow it, with guardrails.

## Why we built it

We wanted to show that safe AI use doesn’t have to mean slow or restricted AI use. The goal is to make the safe path the easy path: employees keep using AI, while the organization gets rules, oversight and evidence in the background. It also let us turn AI governance, which is often discussed only in policy documents, into a working product that people can see and try.

## The main purpose

To let an organization use AI with confidence by enforcing its rules on every AI request and keeping a record of every decision. That breaks into three parts.

- **Protect.** Keep secrets and sensitive data away from AI models, and unsafe replies away from people.
- **Control.** Allow only approved models, and send risky requests to human review.
- **Prove.** Keep an audit trail of who, what, when and which decision, without storing the message text.

## What the tool does

- **AI Assistant.** A chat screen where each message is checked before it’s sent and each reply is checked before it’s shown.
- **Model Registry.** The list of AI models with owner, department, risk level and approval status.
- **Policy Management.** The rules that decide what happens to each kind of request.
- **Security Monitoring and Violations.** A view of blocked, redacted and held requests, and the incidents detected.
- **Audit Logs.** A record of every request and decision, without the message content.
- **Dashboard.** Totals and trends for leadership, including usage by model and department.

## Who uses it

| Person | How they use it |
| --- | --- |
| Employee | Chats with AI and gets clear feedback when a message is masked, held or blocked |
| Reviewer | Decides on held requests, such as those involving patient information (planned) |
| AI governance lead | Approves models and maintains the rules |
| Security and compliance team | Monitors violations and uses the audit log as evidence |
| Leadership | Reads the dashboard to see how AI is being used |

## Where it applies

- **Healthcare.** Keep patient information out of AI tools, and hold such requests for review.
- **Finance.** Stop account numbers, card numbers and credentials from being shared.
- **Legal and consulting.** Keep confidential client material on approved models only.
- **Software teams.** Stop API keys, passwords and connection strings from being pasted into prompts.
- **Any organization.** Show customers and auditors that AI use is governed.

## What “AI governance” means here

AI governance is the set of rules, roles and records that keep AI use safe, lawful and accountable. In this product, the inventory is the Model Registry, the written rules are Policy Management, enforcement is the check on every request and reply, human oversight is the hold-for-review decision, and evidence is the Audit Log.

## Where the project stands

The current version is a working prototype built to demonstrate the idea. It’s a web interface with a database that runs inside the browser, and it uses Google’s Gemini model for answers. The checks are simple pattern rules, all dashboard and registry data is fictional demonstration data, and automated tests cover the checks, the request flow and the AI connection.

> **Honest limits.** Because everything runs in the browser, a technical user could bypass the checks. This version demonstrates the workflow but doesn’t provide real protection. There’s also no real sign-in or role system yet, and policies are displayed but can’t be edited.

## Next steps

- Move enforcement to a server so it can’t be bypassed.
- Add company sign-in and roles, so each person only sees and does what they should.
- Make policies editable and have them drive the checks, with a history of every change.
- Add an approvals queue for held requests and new models, with separation of duties so nobody approves their own request.

## Technologies & stack

`AI governance` `Prototype` `Gemini` `Browser-based`

> SecureAI Gateway lets organizations say yes to AI by making sure every request follows the rules and leaves a record.