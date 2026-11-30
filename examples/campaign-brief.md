# Example: campaign-brief

The company and every number below are made up, to show the shape of the output.

## Input

> Plan a campaign for Lumo, a new budgeting app. We have USD 40,000 for 6 weeks in Indonesia. Last test: cost per sign-up about USD 1.20, but only 1 in 5 sign-ups connect a bank account. We want people who actually use it.

## Output

```
Goal          5,000 new activated users in 6 weeks
Main metric   activated users (connected a bank account and set a first budget), target 5,000
Audience      salaried 22 to 35 year olds in big cities who already use a mobile bank app;
              not students without income
Message       "See where your salary goes, in 2 minutes." Proof: the app's own 2-minute setup
Funnel        ad view -> install -> sign-up -> bank connected -> first budget
              weakest step today: sign-up to bank connected (about 20%)
Channels      Meta and TikTok (create the want, 55%), Google search (catch intent, 25%),
              partner e-wallet placement (borrow trust, 20%)
Tests         1. Does a "connect in 2 minutes" screen lift connection rate? 2 weeks, judged on connections
              2. Creator videos vs product demos on TikTok, judged on cost per activated user
Measurement   GA4 and app events on every funnel step, one naming rule for campaigns,
              one weekly dashboard read on Mondays
Risks         activation stays at 20%: shift 15% of budget to onboarding fixes and lifecycle messages
```

Assumptions to replace after week 1: cost per install, install-to-sign-up rate, partner reach.
