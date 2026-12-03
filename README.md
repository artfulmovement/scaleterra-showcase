# Scaleterra

A multi-tenant platform that finds where small restaurants and shops lose margin, then automates the fix.

![Scaleterra site hero](assets/scaleterra-site-hero-1280.jpg)

Public site: [scaleterra.ai](https://www.scaleterra.ai). Built with a small founding team.
The source code is private. This repo shows what it does and how it works.

## The problem

Small operators leak margin in labor, discounts, vendor costs and manual admin.
They cannot see it, because the data sits in separate POS, payroll, reservation and accounting systems.
The first version was a one-off tool for one restaurant. It had to serve many businesses without a fork per customer.

## How it works

One Next.js and Supabase codebase serves every customer.
Each row carries a tenant id, and Postgres row-level security keeps tenants apart.
A per-tenant feature flag table decides what each customer sees.
Raw POS and reservation payloads land in an ingest table, then get normalized into per-domain tables.
Scheduled jobs run a morning ingest check, an alert pass and a daily digest.
Operators work in a cross-tenant console with a client CRM, a feature library and per-client toggles.
A Telegram intake bot parses forms, photos and pasted text with an LLM and files a new prospect.

```mermaid
flowchart LR
  A["POS and reservation data"] --> B["Ingest jobs"]
  B --> C["Postgres with row-level security"]
  C --> D["Savings analysis"]
  C --> E["Operator console"]
  F["Telegram intake bot"] --> C
  D --> G["Tenant dashboards"]
```

## Screens

What the service looks for and automates:

![What we do page](assets/scaleterra-site-what-we-do-1280.jpg)

Home page at phone width:

<img src="assets/scaleterra-site-home-390.jpg" alt="Home page at phone width" width="300">

## Stack

TypeScript, React 19, Next.js 15, Tailwind, Supabase (Postgres, auth, row-level security, storage), Vercel, Vitest, Telegram Bot API, Claude API.

## Scale

Counted on 2026-12-03.

| | |
| --- | --- |
| App | 52 pages, 175 TypeScript files, about 31,000 lines |
| Database | 38 migrations |
| Platform commits | 115, multi-tenant work since 2026-06-15 |
| Decisions logged | 22 architecture decisions, 43 tracked issues |
| Scheduled jobs | 4 Vercel crons |

## What was hard

**Row-level security that called itself.**
A policy on the admin table queried the admin table, and Postgres failed with infinite recursion.
The check moved into a security-definer function, which reads the table without re-entering the policy.

**One codebase, many customers.**
Tenant ids, row-level security and feature flags replace a separate deploy per customer.
Provisioning is one all-or-nothing step: create the tenant, enable features, send invites and seed config.

**A group-chat bot that stays quiet.**
A bot reading every group message would download and parse every PDF and photo posted there.
The router now returns before any download unless the message is a command, a mention or a reply to the bot.

## Status

Early build. The public site is live, and the console, CRM and intake bot run on previews. Billing and the production cutover are next.
