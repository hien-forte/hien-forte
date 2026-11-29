# Hi, I'm Hien 👋

### Technical Account Manager · Solutions Engineer · AI-Native Builder

I've spent about 10 years in fintech, payments, and SaaS as the technical person on enterprise accounts, first as a solutions engineer and later running technical account management. Over that stretch I launched 20+ API integration partnerships and wrote the specs behind them, kept a 98% retention rate on the accounts I owned, and had a hand in several million dollars of new business. I'm the person who's comfortable sitting in an executive review in the morning and heads-down on a broken integration by the afternoon.

Late in 2024 I stepped back from full-time work to be around for my son. I didn't sit still. I taught myself to ship real software by directing AI coding tools, and I used that to build and launch an actual product. He starts preschool this fall, so I'm ready to head back to full-time work with a lot more technical range than I had when I left.

## FORTE Health, the thing I built

[fortehealth.co](https://fortehealth.co) is a telehealth company I started and took all the way to a live, LegitScript-certified product, mostly on my own. I owned all of it: the brand, the marketing site, the patient intake, the portal with its provider and admin tools, Stripe billing, the compliance program, and the analytics and ad-tracking setup my marketing partner runs on now.

I'll be straight about how I built it, since it comes up in technical interviews. I didn't hand-write the production code. I wrote detailed specs, pointed Claude Code at them, and read every line that shipped. The architecture, the roadmap, and the build-or-buy calls were mine. It's honestly the same job I did as a solutions engineer, just closer to the keyboard: get up to speed on a new domain quickly and make a pile of separate systems behave like one product, this time with real healthcare compliance rules to stay inside of.

Today it's a working funnel end to end, from the marketing site through the questionnaire, clinician review, prescription, payment, and shipment tracking. I didn't treat compliance as an afterthought either. I built the HIPAA program (risk assessment, BAAs, policies) in from the start, and I ran a security audit of the backend before turning on any paid traffic.

## How it fits together

```mermaid
flowchart LR
    V([Visitor]) --> MKT[Marketing site<br/>Framer]
    MKT --> RT{Edge router<br/>Cloudflare Worker}
    RT --> INTAKE[Patient intake apps<br/>Cloudflare Pages]
    RT --> TH[Telehealth platform<br/>clinician review + Rx]
    INTAKE --> TH
    TH --> PAY[Payments<br/>Stripe]
    TH --> PORTAL[Patient + provider + admin portal<br/>Supabase + edge functions]
    MKT & INTAKE & TH --> TRK[Analytics + ad attribution<br/>GTM · GA4 · Meta CAPI]
    PORTAL --> DB[(Postgres + RLS)]
```

*This is the high-level shape. The code itself is private since it's a live healthcare app, but I'm glad to walk through it.*

Under the hood: Cloudflare (Workers, Pages, DNS, edge rules), Supabase and Postgres with row-level security and edge functions, Stripe, a telehealth engine, Framer, and a GTM / GA4 / Meta Conversions API tracking pipeline.

## Kopperss Design, the studio side

[Kopperss Design](https://kopperssdesign.com) is an AI-native design studio I started to help local small businesses bring their tech stack up to date. Most of them are running on something that hasn't been touched in years: a Facebook page doing the job of a website, a spreadsheet doing the job of a CRM, a phone line doing the job of online ordering. It costs them customers and hours every week.

The studio came out of the work, not the other way round. I took on a couple of local builds, noticed I was solving the same problem each time, and realised that building with AI the way I do at FORTE meant one person could deliver what these shops would otherwise need an agency for, at a price they'd actually pay.

Every project starts with the same questions: who is this brand, what do they want to portray, and how do they want to interact with their customers? Once I have those answers I design and build the whole thing, front end to back end. I built the studio's own identity too, from the logo system to the landing page, and the site doubles as the portfolio with live, clickable versions of each build.

Six client builds so far:

- **[JadeCow Creamery](https://jadecowcreamery.com)** hired me to build their website and a custom CRM. The CRM pulls in their point-of-sale data, cleans it up, ties it to their customer list and email signups, and tracks promo codes, campaigns, and what each customer spends. I then shipped a fully functioning outbound email marketing inside their admin portal: campaigns to the full list or selected members, five branded templates plus a custom template builder, and live DKIM-authenticated sending from their own domain on Cloudflare's email infrastructure. Different world from telehealth, real client, real deadline, and the approach held up. In 2026 they came back for a [full brand program](https://kopperssdesign.com/jadecow/showcase/): a refreshed logo, a twelve-pose mascot library, printed cups with production-ready dielines, an apparel line, a collectible plush series with blind-box packaging, and two waves of ad creative, all delivered as print-ready kits their manufacturers work from.
- **[Delicious Donuts](https://kopperssdesign.com/deliciousdonuts/)** is a Portland institution whose site hadn't been touched since 2016. I audited the old site, rebuilt their brand kit from the logo up, and designed a five-page redesign with imagery I generated to match. Then I built them a [custom online ordering page](https://kopperssdesign.com/deliciousdonuts/order/) that integrates directly with their Clover POS: card checkout with payment processing, promo codes, tips, and their real baker's dozen pricing worked into the cart logic. The [before and after](https://kopperssdesign.com/compare/deliciousdonuts/) says it better than I can.
- **[Sap Heng Thai & Laos](https://kopperssdesign.com/sapheng/)** is a locally operated, family owned Thai and Lao food cart in Portland with nothing online but a Facebook page, an Instagram, and a handful of Yelp reviews. I rebuilt their brand from the ground up: a full brand kit, a logo suite in three lockups, a hand-illustrated website carrying their complete 60-item menu, ad creatives, and a new print-ready menu board, all matched to their existing online presence and shaped by direction from the owners to bring forth one cohesive brand identity.
- **[True Chiropractic](https://kopperssdesign.com/truechiropractic/)** is a Portland chiropractic practice that needed a modern web presence. Instead of pitching one idea, I designed and built six working website directions and put them side by side on a single presentation page, so the doctor could click through real pages rather than react to static mockups.
- **[M&G Insurance PDX](https://kopperssdesign.com/mginsurance/showcase/)** is a bilingual insurance broker. I took the discovery conversation and turned it into nine complete brand directions, each one a working website with its own banner, business card and ad set, presented on one page where he can compare palettes and open any prototype.
- **[Dee's Auto Garage](https://kopperssdesign.com/deesauto/)** *(in progress)* is an independent two-bay shop in Portland that was running its whole business out of Instagram DMs. They had a logo and nothing else. I built the [full brand system](https://kopperssdesign.com/deesauto/brand) out from that badge, then a site that replaces "DM me for a quote" with a real intake form capturing vehicle, mileage, modifications and symptoms. Every photo on it is the shop's own work, pulled from their feed and put through one grading pass so forty-five phone snaps read as a single set. Phase two was a [complete shop operating system](https://kopperssdesign.com/deesauto/crm/): a job board from request to collection, digital vehicle inspections, estimates a customer approves line by line from their phone with the total updating live, and reports with revenue forecasting capped by real bay capacity. That build is what became TorqueOS, below.

The thread through all of it: design and engineering are one process for me, not a handoff. The same project that gets the brand kit and the art direction also gets the CRM, the payment processing, or the POS integration, and it ships as one product. Telehealth compliance, ice cream loyalty data, donut shop point of sale, food cart branding, auto shop operations. The domain changes, the end-to-end approach doesn't.

## TorqueOS, the product the client work turned into

About halfway through building Dee's shop software I realised I was making decisions that had nothing to do with Dee's: how a technician gets assigned work, what happens to an estimate nobody approves, who owns the invoice once a payment processor is in the picture. Every independent shop has those same questions, so I split the codebase off and started building [TorqueOS](https://kopperssdesign.com/torqueos/) as a product. A white-label operating system a shop runs its whole business on, from their website and intake through to the invoice.

It's multi-tenant from the schema up, not bolted on afterwards. Row-level security on every table, a platform console kept separate from the shop-facing app, and per-tenant branding where a shop's own colour drives the interface and its estimates. The prototype is clickable end to end, and the shop switcher in the demo re-skins everything as you move between tenants.

Two decisions I'd defend in an interview. The first is that **the invoice stays in TorqueOS and the payment processor is only a rail**, because the alternative quietly hands your customer relationship to whoever runs the card. The second is the pricing, which I rebuilt three times before it held up.

So I wrote the business case behind it: who buys this, what they'd pay, what it costs to serve them, and what the competitors actually charge. That last part took the longest. I'd been holding our full tier up against their cheapest plan, which made us look expensive, until I read the plans properly and found their cheapest plan doesn't do half of what ours does. Texting was the same story. One competitor bundles it, we were going to charge per message, and there's a volume where that tips us into being the pricier one. You only catch either of those by reading the fine print.

```mermaid
flowchart LR
    OP([Operator, me]) --> CONSOLE[Platform console<br/>provision · features · billing]
    CONSOLE -.provisions.-> SHOP
    CUST([Car owner]) --> SITE[Shop website<br/>one of six templates]
    SITE --> SHOP[Shop app<br/>job board · inspections · estimates]
    OWNER([Shop owner + technicians]) --> SHOP
    SHOP --> APPROVE[Approve from a phone<br/>line by line, live total]
    APPROVE --> PAY[Payments<br/>Stripe or the shop's own Square]
    SHOP --> DB[(Postgres<br/>row-level security per shop)]
    SHOP --> BRAND{{Per-tenant branding<br/>one colour in, contrast checked}}
```

It's a working prototype on sample data, not a live business with paying shops. There's no production backend yet and that's deliberate, since I'd rather get the model right than have a database to show for it. Dee's is the design partner, and two more Portland specialist shops are giving feedback.

## How I work

Hand me a messy problem and not much runway and I'm happy. I get to know the domain, figure out the one or two things that actually move the needle, build the smallest version that works, and then make it solid. I care about shipping, and I care about whoever ends up using the thing. That second part comes straight from ten years of pre-sales and account management.

Day to day I lean on Claude Code and Cursor to build, ChatGPT and Perplexity to research and think through problems, Gumloop for automation, and Higgsfield and Claude for design, plus Figma, Framer, and Supabase.

## Before this

- **Toast**, Senior Solutions Engineer. Ran the technical sale and delivery for a national brand's move off legacy Micros, a 16-month phased rollout with no disruption, and built out 20+ third-party API integrations, writing the specs and running the developer enablement behind them.
- **Otter**, Technical Account Manager. Took a near-churn enterprise client with 1,700+ storefronts from a 75% integration success rate to 98% in two quarters. The real fix was a missing change-management process, so I built the SOP and monitoring and we landed a three-year renewal.
- **Docusign**, Technical Customer Success Manager. Owned post-sale for enterprise financial-services accounts and caught integration problems with API and SQL analysis before customers ran into them.

Full history is on LinkedIn.

## Find me

- 🌐 My product: [fortehealth.co](https://fortehealth.co)
- 🔧 My second product: [TorqueOS](https://kopperssdesign.com/torqueos/), shop software for independent garages
- 🎨 My studio: [kopperssdesign.com](https://kopperssdesign.com)
- 🍦 Client builds: [jadecowcreamery.com](https://jadecowcreamery.com) · [Delicious Donuts](https://kopperssdesign.com/deliciousdonuts/) · [Sap Heng Thai & Laos](https://kopperssdesign.com/sapheng/) · [True Chiropractic](https://kopperssdesign.com/truechiropractic/) · [M&G Insurance](https://kopperssdesign.com/mginsurance/showcase/) · [Dee's Auto Garage](https://kopperssdesign.com/deesauto/)
- 💼 LinkedIn: [in/hnguyen05](https://www.linkedin.com/in/hnguyen05/)
- 📫 hien.nguyen.work86@gmail.com

I'm looking for Forward-Deployed Engineer, Solutions Engineering, and Technical Account Management roles, remote in the US.
