# Customer-Service Agent: answers from a reviewed knowledge base, people for judgment

An AI customer-service agent that runs a licensing-services company's customer inbox on WeChat Work (企业微信 微信客服) alongside its staff. Two bots are live: one for pre-sales questions, one for customers whose application is in progress.

**Status:** live for a client since September 2026 · private source · built and operated solo

## The problem

A small agency answers the same questions all day: what documents are needed, how to fill a form, where is my application. Customers send screenshots and voice notes, in Chinese and English, at all hours. Staff reply on working days.

Handing the inbox to a model creates three risks:

- It promises what it cannot know: a submission date, an approval date, a discount.
- It answers from general knowledge instead of the agency's own rules, which change by state and by year.
- It transfers to a person too easily, so the staff end up answering everything anyway.

So the agent follows one rule. **It answers only from material the staff have reviewed, and it never makes a promise.** Anything that needs judgment goes to a person, with context attached.

## Architecture

```mermaid
flowchart LR
  W["WeChat Work<br/>customer-service API"] --> G["Gateway<br/>per-customer memory"]
  G --> V["Vision / speech model<br/>screenshots, voice notes"]
  G --> R["Router<br/>answerable or not?"]
  V --> R
  R -- answerable --> T["Text model<br/>reply from context + knowledge"]
  R -- needs judgment --> H["Handoff to staff<br/>with internal summary"]
  K[("Reviewed knowledge base")] --> T
  C[("Case records<br/>agency system")] --> T
  T --> W
  H --> S["Supervisor console"]
  S --> W
```

- Images and voice notes go through a multimodal model first; a text model writes the final reply.
- Every reply is generated from context plus knowledge. There are no fixed-answer routes; the FAQ is knowledge material, not a script.
- Replies are short, like a chat message, and sound like the business, not like an assistant.
- Customer, staff and bot messages are persisted, so the agent remembers each customer and the staff's answers become reusable.
- Staff work from a supervisor console: one phone-friendly web page with every conversation from both bots. They take over, reply with text, voice or images, then hand the conversation back to the agent. The customer stays in the same WeChat chat throughout.

## Where the model stops

| Situation | Model | Code | Person |
|---|---|---|---|
| Greeting, onboarding | Collects the basics in conversation | Creates or links the customer record | — |
| How-to and document questions | Answers from the reviewed knowledge base, cites nothing it was not given | Blocks topics not yet opened for auto-reply | Reviews new question types weekly |
| Price | May quote from the published list | Detects bargaining and off-list cases, routes to a person | Decides any exception; those prices never enter the model |
| Application progress | Reports the recorded status | Reads status from the case system; no dates are generated | Owns every commitment to a date |
| Missing or returned documents, phone requests | Nothing | Hands off with an internal summary | Takes the conversation |
| Sensitive personal data | Never asks for it in chat | Points to the secure form once | — |

## Key design decisions

**1. Knowledge first, scripts never.** Every answer is written by the model from the reviewed knowledge base and the conversation. A fixed-answer FAQ feels robotic and breaks on the first rephrasing. *Prevents:* stale canned replies, and answers from the model's general knowledge.

**2. No promises.** Dates and prices are the two things customers push on and the two things the agent cannot own. Status comes from the case record as it is; prices come from the published list only. Everything else goes to a person. *Prevents:* a model commitment the business has to honor.

**3. Learn slowly, on purpose.** A staff answer is reusable immediately for that customer. For everyone else, it has to pass review. Staff can mark any agent reply wrong, or leave an internal note in text or voice; notes never reach the customer. A model turns these into draft knowledge cards, and only cards the owner approves and publishes change answers for other customers. Prices, discounts and refunds never become cards. A weekly review groups the week's handoffs, wrong marks and reusable staff answers, with every count taken from the database. *Prevents:* the agent teaching itself a mistake.

**4. Handoff with context, not tickets.** When a person takes over, they get an internal summary of the conversation. The customer sees no ticket number, no menu, no "your request has been logged". *Prevents:* the customer repeating themselves, and the staff reading a transcript to catch up.

**5. Do not transfer too easily.** Most customers who have paid want to know that someone is on their case. The agent gives that reassurance itself, from the record, and reserves people for decisions. *Prevents:* the staff becoming the bot's fallback for every message.

## What I'd do next

- Measure handoff rate and "mark wrong" rate per question type, so opening a new type is a decision based on numbers.

---

Source is private. Happy to chat about how it works. · [All case studies](../README.md) · [Portfolio](https://dian-mitux.github.io)
