---
name: whatsapp-ai-agent
description: Design an AI agent that serves customers and the business owner on WhatsApp (and Instagram DMs), covering who it talks to, what it may do (orders, bookings, payments, receipts, loyalty), the tools it calls, rich messages (buttons, lists, images, files), owner commands, handover to a person, keeping AI costs low with rules and a cache before the model, and how to test it. Use when someone wants to build or improve a WhatsApp chatbot or AI assistant for a business, add AI to a WhatsApp Business number, or cut the cost of an AI that answers customers.
---

# WhatsApp AI agent

A good WhatsApp agent feels like the best person at the counter: it knows the shop, answers in seconds, takes the order, and knows when to call the owner. It is built from the shop's real data and tools, not from a clever prompt.

## Ask first

1. **The business**: what it sells, its kind (restaurant, salon, clinic, shop, hotel and so on), languages, opening hours.
2. **Who the agent talks to**: customers, the owner and staff, new prospects, partners. Each is a separate role.
3. **What it may do on its own**, and what always needs a person.
4. **The data it can use**: menu or catalogue with prices and stock, hours, address, policies, bookings, orders, loyalty points.
5. **How customers pay**: payment links, QR codes, bank transfer, cash.
6. **The WhatsApp setup**: Business app or Business Platform (API), the provider, and approved message templates.

## Method

1. **Separate the roles.** Write one short brief per role: customer-facing, owner-facing, and (if the business sells to other businesses) a sales or onboarding role. Each role has its own tone, its own tools and its own limits. An owner command must never be reachable from a customer chat.
2. **Give it tools, not freedom.** Every action is a tool that reads or writes real data: check an order, create an order, take a payment, send a receipt, check booking times, book, change or cancel, join the member programme, redeem points, send the menu file, hand over to a person. The model chooses a tool; the tool decides what is true. Prices, stock and times always come from the data, never from the model's memory.
3. **Answer cheaply first, with AI last.** In order:
   - *Rules*: common questions (hours, "are you open now", address, Wi-Fi, "is my order ready") answered from saved facts by code, with no AI.
   - *Quick flows*: short requests like "book" or "see the menu" go straight to buttons or a list built by code.
   - *Cache*: repeat questions reuse an earlier approved answer, refreshed when the shop's facts change.
   - *AI*: only what is left goes to the model, starting with a small, fast model and moving up only when its answer is not usable.
   - *Fallback*: if the AI is down, reply from saved facts or hold the message and alert a person.
   Track AI spend per business against a monthly budget tied to the plan price.
4. **Use WhatsApp's rich messages.** Buttons and lists for choices, product photos with the reply, the menu or price list as a PDF, a payment QR or link, a picture receipt after payment. One question at a time; fewer typed answers, fewer mistakes.
5. **Respect the 24-hour window.** Inside it, free replies. Outside it, only approved templates (order ready, booking reminder, receipt). Plan every automatic message as a template from the start.
6. **Give the owner a WhatsApp control room.** Verified owner numbers can ask for today's sales, list orders, mark an order paid, change stock or prices, open or close the shop, add a promo, and get a morning summary. Simple commands go through a rule parser first, with no AI.
7. **Keep a person in the loop.** For anything uncertain, a complaint, a refund, an unusual request or an unhappy customer, the agent drafts a reply for the owner to approve, or hands over with a short summary. It never promises what the shop has not set.
8. **Handle real messages.** Voice notes (transcribe them), photos (read a payment proof or a product question), typos and local slang, several questions in one message, and people who switch language.
9. **Test with real conversations before switching on.** A test list of everyday questions per business kind, plus hard ones: angry customer, wrong price, item out of stock, payment failed, booking clash, a prompt that tries to make the agent ignore its rules. Every answer is checked against the shop's data.
10. **Measure what matters.** Time to first reply, share answered without a person, orders and bookings taken, revenue through chat, handovers, complaints, AI cost per conversation.

## Output

```
Roles         each role: who, tone, tools, limits
Tools         each tool: what it reads or writes, who may call it
Answer order  rules, quick flows, cache, AI, fallback, with examples of each
Messages      buttons, lists, files, payment, receipts used in each flow
Templates     every message sent outside the 24-hour window
Owner mode    commands, verification, morning summary
Handover      when the agent drafts for approval, when it hands over, what it sends the person
Tests         the test list and the pass rules
Metrics       reply time, self-served share, revenue, handovers, AI cost
```

## Rules

- Never invent a price, a policy, stock or a time. If the data does not say, ask a person.
- Never expose one customer's data to another, or owner tools to a customer.
- Never send payment details or personal data the chat does not need.
- Messages only to people who opted in; stop at once when asked.

## Where this comes from

Sosmed AI, built solo: Sosi, a WhatsApp and Instagram AI assistant for Indonesian small businesses (restaurants, bakeries, salons, clinics, pet shops, studios, shops and more). Sosi answers customers, takes orders and bookings, takes payment by QRIS or a payment link, sends a picture receipt, runs a member and points programme, and drafts replies for the owner to approve. Owners run the shop from WhatsApp: sales reports, orders, stock, prices and a rule-based morning brief. Common questions are answered by rules and a cache before any AI is called, and every AI call counts against a monthly budget per business.
