---
name: email-automation
description: Design and set up email automation that runs on its own and stays safe, covering events and triggers, segments, send rules (timing, caps, quiet hours), consent and unsubscribe, deliverability (SPF, DKIM, DMARC), testing, monitoring and the choice of tool. Use when someone asks to automate emails, set up a marketing automation or CRM flow, connect product events to email, fix emails landing in spam, or choose an email tool. For the content of a sequence itself, use lifecycle-sequence.
---

# Email automation

An automation keeps sending after everyone has stopped watching it. So the work is less about the first email and more about the rules that stop it sending the wrong thing, to the wrong person, too often, or into spam, months later.

## Ask first

1. **What should happen, in one sentence**: "When someone signs up and does not finish setup in 2 days, remind them once."
2. **Where the events come from**: the product, a form, a store, a CRM, a payment system.
3. **The tool in use**, if any, and its plan limits (sends per day or month).
4. **The sending domain**, and whether SPF, DKIM and DMARC are already set up.
5. **Consent**: what each person agreed to receive, and where that is recorded.
6. **Markets**: countries and time zones, and any rules there (GDPR in Europe, anti-spam laws elsewhere).

## Method

1. **Map the flow as trigger, wait, condition, send, stop.** Write every flow this way before building it. If any part is vague, the flow will misfire.
2. **Separate the two kinds of email.**
   - *Transactional*: receipts, password resets, account notices. Always sent, no marketing in them.
   - *Optional*: tips, newsletters, offers, nudges. Sent only with consent, always with a one-click unsubscribe.
   Mixing them breaks the law in many markets and teaches spam filters to distrust the transactional ones.
3. **Trigger on events, not lists.** "Did not finish setup", "plan ended", "no sign-in for 21 days". Name each event clearly and log it once.
4. **Build the guards before the emails.**
   - Each email at most once per person (keep a record of what was sent, and check it before sending).
   - A cap on optional emails per person per day and per week, across all flows.
   - Send at a sensible local hour in the person's own time zone.
   - A daily total cap, kept under the tool's limit, with important emails sent first.
   - Stop the flow the moment the person does the thing it asks for.
   - Never send to anyone who unsubscribed, complained or bounced.
5. **Set up deliverability once, properly.**
   - SPF and DKIM on the sending domain, aligned with the From address.
   - DMARC published, starting at `p=none` to collect reports, then tightened once the reports are clean.
   - A real reply-to address someone reads.
   - Bounces and complaints handled automatically (removed from future sends).
   - Warm up a new domain slowly; do not start with a large blast.
6. **Write a plain-text version for every email** and keep pictures optional. Many inboxes block images, and nothing important should only be in an image.
7. **Test before switching on.** Send each email to yourself in Gmail, Outlook and on a phone, light and dark mode. Run the flow against a few test accounts and check the record of what was sent.
8. **Watch it after launch.** Deliveries, bounces, complaints, unsubscribes, and the action each flow is meant to drive. Set an alert if sends stop or spike. Opens are unreliable because of privacy features; judge flows by actions.
9. **Choose the tool by the job.** Product events and developer control suit tools with an API (for example Resend or Customer.io). Online stores suit tools built around purchases (for example Klaviyo). Sales and CRM-led teams suit tools tied to the CRM (for example HubSpot). Keep the number of tools sending from one domain small.

## Output

```
Flows         each flow: trigger, wait, condition, email, stop rule
Email types   which are transactional, which are optional
Guards        once-only rule, per-person caps, local send time, daily cap, priority
Consent       where it is stored, how unsubscribe works, laws that apply
Domain        SPF, DKIM, DMARC status and the changes needed
Events        the list of events to send from the product, with names
Tests         who tests what, on which clients and devices
Monitoring    the metrics, the alerts, who checks and how often
Tool          the recommended tool and why
```

## Rules

- No optional email without consent, and no email at all to someone who opted out.
- Never put a password, a secret code meant for someone else, or private data in an email.
- Never claim an email is personal if it is automated, and always say who it is from.
- Switch new flows on for a small group first, then everyone.

## Where this comes from

CRM and marketing automation for a bank's mobile app, web platform and e-money wallet, where active users grew from 4.5M to 5.2M; and email systems built into SaaS products: event-triggered lifecycle emails sent at 10:00 in each reader's time zone, once-only records, daily send caps, one-click unsubscribe, consent records and a domain set up with SPF, DKIM and DMARC.
