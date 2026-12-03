# AI Sales Agent Software: What Does It Really Cost, Which Plan Do You Need, and Is an Agent the Same as an AI SDR? (CloseBot Plans Compared)

Published entry prices for AI sales agent software start at $49 a month (Outbind's Pro plan) and €49 a month billed annually (Cobl's Pro plan), and three tools in this category publish no price at all. CloseBot runs on a fourth model: a free plan capped at 100 messages a month, per-message billing after that, and your own OpenAI or Anthropic API key paying for the model calls. It is the cheapest way to find out whether an agent can qualify and book your leads, and one of the easiest products in the category to misjudge, because the plan fee is only one of three bills you'll pay.

What follows is the full plan table, the per-message math at 500 and 1,000 messages, the settings that decide whether an agent can run wild, and the teams that should buy something else.

> **Quick pick.** If you're testing whether an AI agent can qualify leads and book appointments, start on the Free plan: 100 messages a month at no cost, then $0.08 a message if you go over. Move to Business once you're consistently past that cap, which is what CloseBot's own documentation recommends. The Agency plan only makes sense if you resell agents to clients under your own brand.
> 👉 [See every CloseBot plan and its current price](https://closebot.com/plans?fpr=li87)

## CloseBot's three plans, side by side

CloseBot sells three plan types: Free, Business and Agency. The public plans page doesn't print a dollar figure for Business, so the table below sticks to what is published: the per-message rate, what's bundled, and what gets billed on top.

| Plan | Built for | Message cost | What else you pay | Get started |
| --- | --- | --- | --- | --- |
| **Free** | Testing the tool, one-person businesses, low volume | 100 messages/month included; $0.08 per message beyond that | Your own LLM tokens; knowledge storage | [Start on the Free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | Businesses running agents for their own pipeline | Message costs included in the plan price; wallet-based overage protection past the limit | Your own LLM tokens; knowledge storage | [Check the Business plan price](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies building done-for-you agent services to resell | $0.012 per message, re-billed to clients at your markup | Client wallets funded through your Stripe account; white label setup | [Start the 7-day Agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

**Free** stays free for as long as you stay at or under 100 messages a month. Some of the more advanced job flow actions are locked, so you can build a working agent but not the full set of moves.

**Business** folds message costs into the price you pay. If you exceed your limit, wallet-based overage protection catches it instead of an open-ended bill.

**Agency** is a reseller tier: white label, client-facing wallets funded through your Stripe account, and a flat $0.012 per message you re-bill at whatever markup you set. CloseBot says 1,000+ agencies use it, and describes upgrading from Business to Agency as an easy change in your account rather than a new contract.

### The per-message math

The gap between the Free plan's overage rate and the Agency rate is the number worth understanding before you pick.

- 100 messages: $0 on Free.
- 500 messages: $32 in overage on Free (400 × $0.08).
- 1,000 messages: $72 in overage on Free, against $12 in message cost at the Agency rate of $0.012.

CloseBot's documentation says that if you're going over the free cap often, a Business or Agency plan is the better fit. The rate gap shows why: the Free overage rate is roughly 6.7 times what an Agency account pays per message.

One accounting detail that catches people out. CloseBot bills one message as one segment, except when you use the Agent Node with the "unlimited" option unlocked. In that case you're billed token costs instead, and a single message can consume more than one segment. If your flows lean on the Agent Node, model your volume in segments rather than conversations.

## What the plan price doesn't cover

Three separate bills arrive, and only one of them appears on the plans page.

**Model tokens.** CloseBot V2 requires your own API key from a provider such as Anthropic or OpenAI. Those calls are billed by the provider, not by CloseBot. Budget for two accounts.

**Knowledge library storage.** CloseBot charges on the text size of what you upload, not the file size. For scale, 1MB of text is roughly 1,000 pages, and video uploads are billed on their transcript.

**Overage.** Handled through the wallet once you pass your plan limit.

Compare that with the flat plans elsewhere in the category. Outbind charges $49, $99, $199 or $399 a month depending on tier and states that sending, writing and follow-ups never use credits. Cobl charges €49 a month billed annually with unlimited users and bills for work done on deals rather than per seat. Both give you one number for a budget line. CloseBot gives you three, and only one is published. At low volume that works in your favour. At high volume you have to model it.

## AI sales agent software, AI SDR, copilot: which one are you buying?

The three labels describe different amounts of autonomy, and that difference decides how much of your week the tool actually removes.

An **AI SDR** covers the top of the funnel: finding prospects, first-touch outreach, and handing qualified conversations to a human.

An **AI sales agent** runs a wider loop. Instantly's own definition has it identifying prospects against an ideal customer profile, enriching contacts with verified data, writing and sending outreach, following up on response signals, and booking meetings onto a calendar without a handoff at every step.

A **copilot** drafts and waits. Outbind draws the line cleanly: a copilot writes an email and waits for a rep to approve it, one at a time, while an agent sends within rules, follows up and sorts replies without a rep in the loop for each step.

Outbind also offers the most useful framing I've seen for the terminology: "AI SDR" names the job, "AI sales agent" names how the software behaves, acting on its own inside limits you set. A tool waits for a button. An agent acts and reports back.

So settle the job before comparing prices:

- If nobody on your team has time to approve 200 emails a week, you need an agent.
- If your reps already live in a sequence tool and mainly want better drafts, a copilot is enough.
- If the work you want automated is qualifying inbound leads and booking meetings, that's a narrower job than outbound, and the loudest tools in this category aren't built for it.

## Where CloseBot sits in that picture

CloseBot is a conversation agent. What it documents publicly is the talking side: a flow builder that controls what the bot does step by step, a knowledge library it answers from, appointment booking, and native connections to HubSpot and HighLevel. Its own line is that conversation AI is the only focus.

That's a different job from cold outbound. If your problem is "we have 4,000 target accounts and no way to reach them", CloseBot isn't the tool; Instantly (450 million contacts, cold email infrastructure) or Outbind (email plus LinkedIn, from $49 a month) are built for that. If your problem is "leads come in, nobody answers for six hours, and half of them never book", that's the gap CloseBot fills.

Reviews on G2 and Software Finder match that picture. The recurring praise is speed and a natural tone on new leads, the HighLevel integration, automatic booking, custom field updates inside GHL, and a flow builder that gives detailed control over what the bot does. The recurring complaints are a learning curve, thin done-with-you onboarding, and reporting: one reviewer said attributing bookings between the bot and the human team was hard enough to create internal hesitation.

Smaller gripes show up too. One reviewer mentioned a recurring "lost in space" error, another said pricing felt expensive, and a third said the prepaid wallet made it hard to see what was consuming credits until auto-reload was switched on. None of these is disqualifying on its own. Together they suggest budgeting an afternoon for setup and checking the billing dashboard before you push volume through.

## Can you stop an agent from running wild?

This is the question vendor pages answer least, so here are the switches that actually matter, and what each vendor publishes about them.

Outbind publishes the most detail: Autopilot adds at most 20 new leads and sends at most 60 emails a day on Pro, rising to 200 leads and 600 emails on Team Scale; email goes out only between 8am and 8pm in the recipient's time zone; a flow ends the moment someone replies; every signal is hashed on arrival so a retry can't send the same thing twice; and you can run the agent fully automatic, after your approval, or fully manual.

Lyzr publishes a different set aimed at enterprise buyers: human-in-the-loop approval for all messages if you want it, compliance checks for regulated industries, message throttling, and role-based permissions.

CloseBot's published controls are built around the flow and the wallet. The flow builder gives step-level control over what the bot says and does, which several reviewers name as the reason they chose it. Wallet-based overage protection caps what happens when you exceed your message limit. The Free plan's 100-message ceiling is itself a hard stop.

What CloseBot's public pages don't spell out is a daily send cap or quiet hours. If your buyers sit in another time zone, or you want a rule that nothing goes out after 9pm, ask before you buy. It's a trivial setting when it exists and a support ticket when it doesn't.

## Who should buy something else

Being direct about this saves everyone a refund request, and CloseBot doesn't issue refunds.

- **Cold outbound at volume.** Instantly or Outbind. Neither is a conversation agent in CloseBot's sense.
- **Phone calls.** Murf runs inbound and outbound voice agents, integrates with Salesforce, HubSpot, Zoho and Pipedrive, and prices on a custom basis with no public number.
- **Enterprise email plus LinkedIn with compliance approval and Salesforce sync.** Lyzr lists native bi-directional Salesforce and HubSpot sync, a compliance engine and message throttling, with no price on the page. Its FAQ puts implementation at a few days to two weeks; the same page also mentions 8 weeks from use case to agents running in production.
- **Post-meeting deal work rather than outreach.** Cobl states plainly that it is not an AI SDR and doesn't send outreach at volume. It follows deals, prepares the next move and waits for your approval, at €49 a month billed annually with a 15-day free trial and no card required.

## Before you pay

**There are no refunds.** CloseBot states this outright. The safety net is a free plan plus a 7-day trial of any paid plan before you're billed, so run the trial on real traffic rather than a demo flow.

**You supply the API key.** V2 needs an Anthropic or OpenAI key. If nobody on your team wants to own a provider billing account, factor that in.

**The Agency plan is a business model, not an upgrade.** White label and re-billing only pay off if you're selling agent services to clients. Running your own pipeline, Business is as far as you need to go.

**Message counting depends on your flow.** Unlock the Agent Node and you're billed token costs, where one message can cost more than one segment. Ask how your specific build will be counted before you commit to a volume.

## How to decide

**You want to know whether an agent can qualify and book your leads at all.** Free plan, 100 messages, one real flow built from your own website content. That's the cheapest test available in this category, and it costs nothing but an afternoon.
👉 [Start on the Free plan and see what 100 messages covers](https://app.closebot.com/a?fpr=li87)

**You already answer leads through HubSpot or HighLevel and the cap is the bottleneck.** Move to Business, and confirm the current price in your account first, since it isn't printed on the public plans page.
👉 [Check the Business plan price before you commit](https://closebot.com/plans?fpr=li87)

**You sell agent builds to clients.** Agency, for the white label and the $0.012 per-message rate you re-bill at your own markup.
👉 [Start the 7-day Agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)

Two checks on the way out: whether your flow uses the Agent Node, because it changes how messages are counted, and whether you need quiet hours or a daily cap that CloseBot doesn't publish. Everything else about the plans you can verify in a few minutes.
