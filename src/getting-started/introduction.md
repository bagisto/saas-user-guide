# Introduction

[Multi-Tenant eCommerce](https://bagisto.com/en/laravel-multi-tenant-saas/) in Bagisto lets you run a SaaS platform where many merchants create and manage their own individual stores under a single system. Each merchant — a **tenant** — gets a dedicated storefront and admin panel, while you, the platform owner, manage the infrastructure, subscription plans, and revenue from one place.

::: info What you'll learn
- Who the two audiences of the platform are
- The three multi-tenant database architectures: single database, multiple databases, and hybrid
- What a super admin controls and what a tenant controls
- Where to go next for each task
:::

## Two panels, two audiences

The platform is run from two separate panels.

- The **Super Admin panel** is where you oversee every tenant, subscription plan, and platform-wide setting.
- The **Tenant Admin panel** is a Bagisto-like backend each merchant uses to run their own store.

<ImagePopup src="/images/introduction/multi-tenant.webp" alt="Multi-tenant SaaS platform overview" />

## Multi-tenant database architectures

This guide covers three SaaS database architectures. All three give every tenant its own storefront and admin panel, while differing in how store data is separated and managed.

- **[Single Database](/getting-started/single-database)** — all tenants share one database and are separated by a tenant identifier. A shared schema reduces database administration and can suit merchants with similar service requirements.
- **[Multiple Databases](/getting-started/multi-database)** — each tenant gets its own dedicated database, created when the merchant registers. A separate store database provides a clearer boundary for individual database operations; provisioning, backups, and upgrades need to be managed across tenants.
- **[Hybrid Architecture](/getting-started/hybrid-architecture)** — combines both models in one installation by letting each subscription plan choose between a **shared database** (row-level isolation by `company_id`) and a **dedicated database** per store, with live zero-downtime migration when a tenant upgrades to a dedicated tier.

All three variants provide central platform administration and separate merchant experiences. Database provisioning, reporting internals, and maintenance differ; features and screens should be checked against the installed variant and version.

## Comparing the three architectures

| Consideration | Single database | Multiple databases | Hybrid (Shared + Dedicated) |
| --- | --- | --- | --- |
| Store data | Shared tables with tenant ownership rules | Separate operational database per store | Shared database for shared plans; separate database per store for dedicated plans |
| Platform records | Stored within the shared database design | Central landlord database | Central landlord database |
| New store setup | Initializes tenant records and store data | Provisions a database from a prepared template | Copies template rows into the shared database or clones the template into a dedicated database based on the plan |
| Store isolation | Depends on tenant-scoped access throughout the application | Uses tenant database routing, plus boundaries for files, sessions, cache, and jobs | Query-builder `company_id` enforcement on the shared connection or dedicated DB routing, plus boundaries for files, sessions, cache, and jobs |
| Plan upgrades across modes | Not applicable | Not applicable | Moves a shared tenant to a dedicated database without downtime via change-capture triggers |
| Reporting | Can aggregate shared store tables | Uses selected reporting copies in the landlord | Uses selected reporting copies in the landlord across both shared and dedicated stores |
| Individual recovery | Requires extracting related tenant records | Has a separate database restore boundary; files and platform records still need coordination | Built-in SQL/CSV store export and import with automatic pre-import backups, plus per-DB or per-`company_id` recovery |
| Schema updates | Apply to the shared store schema | Apply across tenant databases and maintain the template | Apply to the shared database, dedicated tenant databases, and template |
| Resource usage | Stores share database capacity | Databases may still share server capacity | Starter/shared plans share one database; dedicated plans can be isolated or placed separately |

Choose based on the service you need to operate: merchant workloads, recovery expectations, data placement, tiered pricing strategy, and the team's ability to maintain the platform. No architecture guarantees a particular tenant capacity or response time on its own. The detailed pages explain the benefits and operating responsibilities of each model.

## What the super admin does

The super admin is the top authority on the platform. From the Super Admin panel you can:

- **Manage tenants** — register merchants, view their store insights, edit them, and sign in as any tenant. See [Tenant Management](/super-admin/tenant-management).
- **Sell subscriptions** — create plans, track purchased plans, and review invoices. See [Plan Management](/subscriptions/plan-management).
- **Run the platform** — manage agents and roles, currencies, exchange rates, webhooks, and themes. See [Agents & Roles](/settings/agents-and-roles).
- **Publish content** — manage CMS pages and platform-wide configuration. See [CMS Pages](/content/cms-pages).

## What a tenant does

A tenant signs up, gets a storefront and admin panel provisioned automatically, and starts selling. A merchant manages products, categories, orders, and customers, chooses a storefront theme allowed by their plan, and reviews their own subscription and invoices. See [Registration & Sign-in](/tenants/registration).

::: tip
New to the platform? If you run the SaaS, start with the [Super Admin Dashboard](/super-admin/dashboard). If you're a merchant setting up a store, start with [Registration & Sign-in](/tenants/registration).
:::
