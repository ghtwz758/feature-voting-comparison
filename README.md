# features.vote vs frill: What Each Costs in Year One, Where the 50-Idea Cap Bites, and Which One Fits an iOS App

features.vote Lite costs $90 a year. Frill Startup costs $264 a year. Both give you a voting board, a public roadmap and a 14-day trial with no credit card, neither has a free plan, and neither charges by voter or tracked user. The differences that cost real money show up a few months in: Frill's entry plan stops at 50 active ideas, features.vote's stops at one project, and only features.vote ships a native SDK for iOS.

Below are both plan lists at current prices, the annual cost at three board sizes, and the four feature gaps that decide the choice.

> **Quick pick.** One product and a tight budget: features.vote Lite at $7.50/mo billed yearly ($90/year) covers a voting board, public roadmap, voter emails and moderation, and voters don't need an account. It's $174 a year cheaper than Frill's entry plan. 👉 [Start the 14-day features.vote trial](https://features.vote/pricing?via=productvotes)

## features.vote plans and prices

Two plans. Votes, voters and tracked users are unlimited on both, which is the whole point of the pricing.

| Plan | Monthly | Billed yearly | Projects | What changes | Get started |
| --- | --- | --- | --- | --- | --- |
| **Lite** | $9/mo | $7.50/mo ($90/yr) | 1 | Public voting board, public roadmap, voter email notifications, moderation, basic customization | [Lite, $7.50/mo yearly](https://features.vote/pricing?via=productvotes) |
| **Growth** | $29/mo | $24.16/mo ($290/yr) | Unlimited | Adds changelog, private boards, custom domain, analytics, comments, user segmentation, team management, removes the "Powered by" tag | [Growth, $24.16/mo yearly](https://features.vote/pricing?via=productvotes) |

No free plan, 14 days to try it without a card.

Lite is a board plus a roadmap. A changelog, private boards, a custom domain and branding removal all sit on Growth. If your plan is to tell voters when their request ships and host the board on your own subdomain, budget $29 rather than $9. 👉 [Compare Lite and Growth side by side](https://features.vote/pricing?via=productvotes)

## What the first year actually costs

The headline prices are $9 and $25. The yearly numbers are what you'll actually pay, and they diverge in three specific places.

| Your situation | features.vote | Frill | Difference |
| --- | --- | --- | --- |
| One product, under 50 ideas, paying monthly | $108/yr (Lite) | $300/yr (Startup) | $192 |
| Same, paying yearly | $90/yr (Lite) | $264/yr (Startup) | $174 |
| You outgrow the entry limits | $290/yr (Growth, unlimited projects) | $528/yr (Business, unlimited ideas) | $238 |

That third row is where most comparisons stop being useful. Frill's Startup plan caps you at 50 active ideas and doesn't define what "active" means or whether archiving an idea frees a slot. A board with steady traffic hits 50 in a few months, and the next plan up is Business at $49/mo, or $44/mo billed yearly. At that point the gap against features.vote Growth ($290/yr) is about $238 a year.

features.vote's limit works differently. Lite covers one project, so a second product pushes the bill to Growth at $290/yr. If you have one product and a busy board, that step never comes.

Frill's add-ons are the other line item worth checking before you commit. Privacy, extra surveys and white labeling are sold separately below the Growth plan, priced between $25 and $100/mo. features.vote includes private boards, a custom domain and branding removal in Growth at $290/yr.

## Frill's plans, for comparison

Frill prices by plan, not by seat, and every paid plan includes unlimited admins and tracked users. Same 14-day trial, no free plan.

| Plan | Monthly | Billed yearly | Limit |
| --- | --- | --- | --- |
| Startup | $25/mo | $22/mo ($264/yr) | 50 active ideas, one board |
| Business | $49/mo | $44/mo ($528/yr) | Unlimited ideas |
| Growth | $149/mo | $136/mo ($1,632/yr) | Adds privacy, surveys, white labeling |
| Enterprise | $349/mo | $319/mo | Compliance and support needs |

Frill ships ideas boards, a roadmap, announcements and in-app surveys in a single widget. Similar-idea detection catches duplicates as people type, a priority matrix scores each idea on benefit against cost, and voters get an email plus an in-app notification when an idea moves to Planned or Shipped. Twenty native integrations cover Slack, Jira, Linear, Trello, Intercom and Zendesk, with a REST API and 28 webhook event types. Discord and Microsoft Teams aren't native, so those two go through Zapier.

## Voting without an account: both do it, the defaults differ

features.vote's pitch is voting without signup, and its pricing page states plainly that cost never scales with votes, voters or tracked users. You can also authenticate users inside your app so they don't log in twice, moderate the board, and watch an activity log of who voted and when.

Frill includes guest and anonymous voting on every plan too. The difference is the default: Frill's guest mode asks for a name and email unless you change it. That's a small field and a large behavioural difference. If the goal is hearing from the silent majority who will not fill in a form, check how the guest flow behaves before you buy either one.

Voter emails are handled differently as well. features.vote notifies voters by email on both plans. Frill sends email and an in-app notification when an idea changes status, and lets you write an announcement and push it into the widget so it appears the next time someone opens your product.

## Mobile: a native SDK against a web widget

This is the cleanest split between the two.

features.vote ships a native SwiftUI SDK covering iOS, iPadOS and macOS, with voting, roadmap and changelog views. The board sits inside the app rather than in a browser view. Its official pages also mention an MCP server so AI agents can manage a board, though that one is worth confirming with them directly before you build around it.

Frill's widget is web-based and its own documentation suggests loading the hosted board in an in-app browser view for native apps. Frill also doesn't capture App Store or Google Play reviews, so mobile feedback has to come in through the widget.

If you ship an iOS app and want feature voting one tap from the home screen, that difference settles it. 👉 [Start with features.vote Lite at $7.50/mo yearly](https://features.vote/pricing?via=productvotes)

## When Frill is the better buy

Frill wins on four things, and for some teams they're worth the extra $174 a year.

**A separate announcements module.** Frill keeps announcements apart from the changelog, so product news doesn't get mixed in with shipped-feature notes. features.vote ties changelog to the Growth plan and doesn't separate the two.

**Deeper widget styling.** If brand consistency in the embedded widget is a hard requirement, Frill gives you more controls. features.vote's customization is described as basic, with more layout options on Growth.

**A larger native integration list.** Twenty integrations plus webhooks, against a smaller set on features.vote. If your workflow runs through Jira, Linear or Intercom and you want the board wired into it on day one, Frill has the head start.

**Many teammates, few voters.** Unlimited admins and tracked users on every paid plan means a ten-person product team pays the same as a two-person one.

## Which one for your situation

- **One product, budget first, website board.** features.vote Lite, $90/yr. Nothing else on this list gets close on entry price.
- **One product that will pass 50 ideas.** features.vote Growth at $290/yr, or Frill Business at $528/yr if you want the announcements module. The 50-idea cap is the single most expensive detail on Frill's pricing page.
- **Two or more products.** features.vote Growth, since Lite covers one project. Frill handles multiple products through topics inside one board rather than separate boards.
- **Feature voting inside an iOS app.** features.vote, for the SwiftUI SDK.
- **Announcements and brand-level widget styling matter more than price.** Frill Business at $44/mo yearly, and check whether you need the white-labeling add-on on top.

## FAQ

**Do either of them have a free plan?**
No. Both offer a 14-day trial without a credit card, then require a paid plan.

**Can people vote without creating an account?**
Yes on both. features.vote markets it as the default behaviour. Frill includes guest and anonymous voting on every plan, with name and email requested by default in guest mode.

**Do either charge by number of voters?**
No. features.vote prices by project count, Frill by plan tier and idea volume. Neither bills per voter, per tracked user or per seat.

**Can I move my existing ideas across?**
Frill supports CSV bulk import and one-click importers for Canny, Aha, Upvoty and Fider. features.vote's pages don't describe a migration path, so ask before you commit if you're coming off another board with years of votes.

**What pushes the bill up on each?**
On features.vote, a second project. On Frill, passing 50 active ideas and any add-on you need below the Growth plan.

## Before you pay

Two things decide this faster than any feature list. Count your active ideas: under 50 and staying there, Frill Startup's ceiling never matters; heading past it, you're comparing $290 against $528 a year. Then check whether the board has to live inside an iOS app, because only features.vote gives you a native SwiftUI SDK for that.

If both answers point the same way, features.vote Lite at $7.50/mo billed yearly is the cheapest way to find out whether your users will actually vote. 👉 [Try features.vote free for 14 days](https://features.vote?via=productvotes)
