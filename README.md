# AI App Builder With Database and Hosting: What's Included, Which Bolt Plan You Need, and What Happens When You Outgrow It

An AI app builder with database and hosting is worth paying for when it gives you four things: a live URL you can put behind your own domain, a database and login you don't have to wire together yourself, a way back when a bad prompt breaks the build, and an exit that doesn't mean starting over. Bolt covers the first three inside a single account. Hosting, custom domains, databases, authentication, file storage and server functions all sit in Bolt Cloud, and publishing takes about a minute from the Publish menu.

The part most comparisons skip is what the tiers actually gate. Bolt's Free plan publishes real sites, but only on a `bolt.host` address, always public, with Bolt branding. Private sites, your own domain and branding removal start on Pro at **$25/month**. Below is the full plan breakdown, the free-tier boundaries across three builders, and the costs that show up after launch.

> **Short answer for most readers:** if you're shipping something real, take Bolt Pro at the 10M-token tier ($25/month monthly, or $18/month billed yearly). It's the first plan with a custom domain, private sharing, no Bolt badge and token rollover. Stay on Free while you're still deciding what the app should be.
> 👉 [Compare Bolt's current plans and token allowances](https://bolt.cello.so/1jCAVtlxjfe)

## What "hosting included" needs to cover before you compare prices

A hosted builder should hand you ten things. Ask which ones are actually in the plan you're buying.

1. Servers that keep the app running outside the preview window.
2. A database for users, orders, records.
3. User accounts and login, including password reset and email confirmation.
4. File storage for uploads, with public and private buckets.
5. A custom domain plus SSL.
6. Auto-scaling and a CDN for traffic spikes.
7. Backups and recovery.
8. Security monitoring.
9. One-click deploy and rollback.
10. App store publishing, if mobile matters.

Bolt Cloud covers items 1 through 8 in one place with no outside accounts: it creates a database when a project needs one (no cap on how many), adds sign-up and login through the database's Authentication settings, provides public and private file storage, and runs backend code as server functions for permission checks and payment processing. Item 9 exists as a one-click publish with version history behind it. Item 10 does not happen inside Bolt.

Five things no builder hands you:

- **A paid tier.** Custom domains require a paid Bolt plan. You can buy a domain through Bolt or connect one you already own.
- **The domain itself**, if you'd rather register it elsewhere.
- **App store developer accounts.** Apple and Google each charge their own fees, and publishing is your step.
- **Payments and email.** Bolt connects to Stripe for one-time payments and subscriptions; you don't store card data yourself.
- **A review of the access rules in your generated app.** Login existing is not the same as the right person seeing the right rows.

On timing: Apple completes 90% of app reviews within 48 hours, but approval can still take days, so start submissions early rather than the week you announce.

## Bolt's plans side by side

Bolt meters building in tokens. The Free plan runs 1M tokens a month with a 300K daily cap. Paid tiers start at 10M with no daily cap and unused tokens rolling over. Teams tokens are per member, not pooled.

| Plan | Monthly tokens | Hosting, domain, database | Price | Get it |
| --- | --- | --- | --- | --- |
| Free | 1M, 300K daily cap | Live site on `bolt.host`, public only, no custom domain, Bolt branding | $0 | [Start on the Free plan](https://bolt.cello.so/1jCAVtlxjfe) |
| Pro 10M | 10M, rollover, no daily cap | Custom domain, private sites, branding removed, SEO boost, 1M web requests | $25/mo, or $18/mo billed yearly | [Open Pro with 10M tokens](https://bolt.cello.so/1jCAVtlxjfe) |
| Pro 26M | 26M, rollover | Same as Pro | $50/mo, or $540/yr | [Check the 26M token tier](https://bolt.cello.so/1jCAVtlxjfe) |
| Pro 55M | 55M, rollover | Same as Pro | $100/mo | [See the 55M token tier](https://bolt.cello.so/1jCAVtlxjfe) |
| Teams | 10M per member | Pro features plus centralized billing, SSO, team templates, priority support | $30 per member/mo, $27 billed yearly | [Compare Teams pricing per seat](https://bolt.cello.so/1jCAVtlxjfe) |
| Enterprise | Custom | Adds audit logs, dedicated infrastructure, advanced security reviews, 24/7 priority support | Custom quote | [View Enterprise options](https://bolt.cello.so/1jCAVtlxjfe) |

Two notes on the numbers. The 26M tier at $540 a year works out to about $45 a month, which is cheaper per token than the 10M tier at $25 monthly, so heavy users should price the yearly option before defaulting to the entry plan. And hosting usage is capped per plan: if a published site hits the plan's hosting limit, it stops displaying publicly until your usage resets at the next billing cycle. A launch-day spike can take a working site offline without any error in your code.

## Can you launch on a free plan? Three builders, three answers

Free tiers differ more than the paid ones. Here's what each actually permits.

**Bolt Free.** You can publish for real, at no cost, on a `bolt.host` subdomain. All Free-plan sites are public, so nothing is hidden from search engines, and you can't attach your own domain. 1M tokens a month with a 300K daily cap gets a small app built; a multi-screen app with auth and payments will burn through it.

**10Web Free.** One app at a time, on a 10Web subdomain, with hosting, database and logins already running. The badge stays on the site. Its paid tiers add a free custom domain (worth up to $30), more projects and credits, premium hosting and badge removal.

**Bubble Free.** Apps on the Free plan can't go live at all. You need a paid plan before anyone outside the editor can visit.

**Adalo Free.** Five prompts a month and 500 records per app. That's a demo allowance, not a launch allowance.

So the honest rule: free tiers are for proving the idea. The moment you need your own domain, a private build, or more than a few hundred records, you're buying a plan.

## Where the second invoice comes from

Subscription price is the number you can see. Usage is the one that surprises people, and the mechanics differ by builder.

Bolt charges in tokens for building, and separately meters hosting against your plan's allowance. Tokens roll over on paid plans, which softens a quiet month, but hosting doesn't roll over: you get what the plan includes, and going past it takes the site off public view until the cycle resets.

Lovable's cloud usage and its built-in AI features draw from the same credit balance you build with, and everyone in a workspace shares that balance. One teammate experimenting on a Friday can consume the runway you budgeted for the month.

Bubble separates AI credits from live app running: when credits run out, the published app keeps working, and visual editing doesn't consume credits. Server work is metered in workload units, and going past the plan's allowance produces overage charges.

Before you commit to any of them, estimate peak traffic against the plan's included capacity, not average traffic.

## Publishing to a URL is not the same as shipping to an app store

This is the gap between a demo and a product. Bolt builds mobile apps with React Native and Expo, and store submission happens outside Bolt, with your own Apple and Google developer accounts. Budget that step if mobile is the point of the project.

The rest of the field splits the same way. Replit can publish to the App Store but not to Google Play yet, which matters if your users are mostly on Android. Base44 wraps a web app in a native shell for store upload. v0 produces web apps only. Softr's mobile output is a PWA. Lovable produces web apps, so stores need a PWA or a wrapper.

Adalo is the outlier: one project exports native iOS (IPA) and Android (AAB) builds plus the web version, and its Builder plan at **$65/month** includes store publishing for two published apps with no caps on actions, users or records. Business runs $200/month, and yearly billing saves 20%, which puts Builder near $52/month. The trade is scope. Adalo apps don't support in-app purchases (payments go through Stripe), real-time video calling, physics-based games, advanced GPU rendering, deep HealthKit or HomeKit integration, or direct Bluetooth hardware control. If your product needs any of those, a native-code path is the honest choice.

## What leaving looks like, and why it matters before you build

Migration cost is set on day one, by where the backend lives, not by what the export button says.

Base44's paid plans export your code, but the backend stays tied to Base44, so moving off means rebuilding that layer somewhere else. v0 runs on your Vercel account and connects to a database through an integration you manage, so the pieces are separate and portable in principle. Bubble offers CSV and JSON data export plus an MCP (beta) route that lets coding agents rebuild the app as a self-hosted codebase.

Cadrant takes the opposite approach: it generates a standard React front end and connects a Supabase backend in your own account, so schema, rows, storage and auth users live in your organisation and the React repository can point elsewhere later. Starter is **$20/month** for 300 credits, up to 5 projects, hosting and a custom domain, with roughly 10 credits per generation, so about 30 builds a month. One caveat: the page's FAQ says source export and GitHub sync start on a Pro plan, while the pricing block lists only Starter, so confirm which tier includes export before you count on it.

The open-source route, the Totalum-ecosystem AI App Builder Open, gives every project its own SQL database with separate dev and live copies, backups, restore, GitHub sync both ways, version history with diffs, custom domains and deploy to Vercel, Docker or any Node host. It also ships with no authentication at all: every route is public, the whole app runs on one API key, and anyone with the URL can use it and spend that key's credits. Add an auth layer before it faces the internet.

## Which setup fits your situation

- **A prototype or internal tool with login and a database:** Bolt Free until the shape is settled, then Pro 10M for the custom domain and private sharing.
- **A customer-facing web app with a real domain:** Bolt Pro, and check the hosting allowance against expected traffic.
- **A native app in both stores without touching code:** Adalo Builder at $65/month, accepting its limits on payments and hardware access.
- **Code ownership and an easy exit:** Cadrant at $20/month with your own Supabase project, or the open-source builder if you can add authentication.
- **White-label or embedded in your own SaaS:** the open-source builder, with an auth layer and your own billing in front of it.

## Before you pay

Three things to confirm on the plan you pick. Is your own domain included, or does it start at the next tier up? Is the database built into the platform, or a separate service you'll configure and pay for? And does your token or credit allowance survive a month of real iteration, including the prompts that go nowhere?

For most people testing whether an idea works, the answer is to start on Free, publish something, and upgrade the moment a `bolt.host` address stops being good enough.

👉 [Check Bolt's plans and pick the token tier you need](https://bolt.cello.so/1jCAVtlxjfe)
