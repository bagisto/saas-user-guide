---
title: Hybrid Multi-Database & Isolation SaaS Architecture
description: Understand Bagisto Hybrid SaaS architecture combining shared-database row-level isolation and dedicated per-tenant databases, with live zero-downtime migration, store export/import, and billing lifecycle management.
---

# Hybrid Architecture

The **hybrid architecture** combines both multi-tenancy models in a single Bagisto SaaS installation. Each subscription plan determines where a tenant's store data is kept:

- **Shared database (`shared`)** — starter and lower-tier tenants share one operational database (`bagisto_tenant_shared`), with every store row strictly isolated by `company_id` at the query-builder level.
- **Dedicated database (`isolated`)** — growth and enterprise tenants receive their own independent Bagisto database (`bagisto_tenant_{username}`) with no shared store tables or `company_id` columns.

When a merchant on a shared plan upgrades to a dedicated plan — or when a platform operator triggers a move — the system migrates that store from the shared database into its own dedicated database **without downtime**.

::: info What you'll learn
- How the landlord, shared, dedicated, and template databases work together
- How subscription plans choose between shared isolation and dedicated databases
- How query-builder enforcement keeps shared tenants completely isolated
- How live zero-downtime migration moves a shared store to a dedicated database
- How store export/import, real-time provisioning progress, and archival billing pause/resume work
:::

## How the architecture works

<svg viewBox="0 0 688 372" role="img" aria-label="Hybrid SaaS architecture with landlord, shared database, and dedicated tenant databases" style="width:100%;height:auto;font-family:var(--vp-font-family-base)">
<title>Hybrid SaaS architecture with landlord, shared database, and dedicated tenant databases</title><defs><marker id="arrow-hybrid" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--vp-c-text-3)"/></marker></defs>
<rect x="16" y="16" width="152" height="48" rx="8" style="fill:var(--vp-c-bg-soft);stroke:var(--vp-c-divider);stroke-width:1"/>
<text x="92" y="45" text-anchor="middle" style="fill:var(--vp-c-text-1);font-size:12px;font-weight:600">Super admin panel</text>
<rect x="184" y="16" width="152" height="48" rx="8" style="fill:var(--vp-c-bg-soft);stroke:var(--vp-c-divider);stroke-width:1"/>
<text x="260" y="45" text-anchor="middle" style="fill:var(--vp-c-text-1);font-size:12px;font-weight:600">Tenant A (Shared)</text>
<rect x="352" y="16" width="152" height="48" rx="8" style="fill:var(--vp-c-bg-soft);stroke:var(--vp-c-divider);stroke-width:1"/>
<text x="428" y="45" text-anchor="middle" style="fill:var(--vp-c-text-1);font-size:12px;font-weight:600">Tenant B (Shared)</text>
<rect x="520" y="16" width="152" height="48" rx="8" style="fill:var(--vp-c-bg-soft);stroke:var(--vp-c-divider);stroke-width:1"/>
<text x="596" y="45" text-anchor="middle" style="fill:var(--vp-c-text-1);font-size:12px;font-weight:600">Tenant C (Dedicated)</text>
<line x1="92" y1="64" x2="92" y2="100" style="stroke:var(--vp-c-text-3);stroke-width:1.2" marker-end="url(#arrow-hybrid)"/>
<line x1="260" y1="64" x2="260" y2="100" style="stroke:var(--vp-c-text-3);stroke-width:1.2" marker-end="url(#arrow-hybrid)"/>
<line x1="428" y1="64" x2="428" y2="100" style="stroke:var(--vp-c-text-3);stroke-width:1.2" marker-end="url(#arrow-hybrid)"/>
<line x1="596" y1="64" x2="596" y2="100" style="stroke:var(--vp-c-text-3);stroke-width:1.2" marker-end="url(#arrow-hybrid)"/>
<rect x="16" y="104" width="656" height="56" rx="8" style="fill:var(--vp-c-brand-soft);stroke:var(--vp-c-brand-1);stroke-width:1"/>
<text x="344" y="128" text-anchor="middle" style="fill:var(--vp-c-text-1);font-size:13px;font-weight:600">Bagisto SaaS platform</text>
<text x="344" y="147" text-anchor="middle" style="fill:var(--vp-c-text-2);font-size:11px">resolves the domain and database mode — scopes shared queries by company_id or routes to a dedicated DB</text>
<line x1="92" y1="160" x2="92" y2="194" style="stroke:var(--vp-c-text-3);stroke-width:1.2" marker-end="url(#arrow-hybrid)"/>
<line x1="260" y1="160" x2="260" y2="194" style="stroke:var(--vp-c-text-3);stroke-width:1.2" marker-end="url(#arrow-hybrid)"/>
<line x1="428" y1="160" x2="428" y2="194" style="stroke:var(--vp-c-text-3);stroke-width:1.2" marker-end="url(#arrow-hybrid)"/>
<line x1="596" y1="160" x2="596" y2="194" style="stroke:var(--vp-c-text-3);stroke-width:1.2" marker-end="url(#arrow-hybrid)"/>
<path d="M 16 214 L 16 322 A 76.0 13 0 0 0 168 322 L 168 214" style="fill:var(--vp-c-bg-soft);stroke:var(--vp-c-brand-1);stroke-width:1.5"/><ellipse cx="92.0" cy="214" rx="76.0" ry="13" style="fill:var(--vp-c-bg-soft);stroke:var(--vp-c-brand-1);stroke-width:1.5"/>
<text x="92" y="250" text-anchor="middle" style="fill:var(--vp-c-text-1);font-size:12px;font-weight:600">Landlord database</text>
<text x="92" y="272" text-anchor="middle" style="fill:var(--vp-c-text-2);font-size:11px">tenants · plans · moves</text>
<text x="92" y="289" text-anchor="middle" style="fill:var(--vp-c-text-2);font-size:11px">billing · reports · queues</text>
<path d="M 184 214 L 184 322 A 160.0 16 0 0 0 504 322 L 504 214" style="fill:var(--vp-c-bg-soft);stroke:var(--vp-c-brand-1);stroke-width:1.5"/><ellipse cx="344.0" cy="214" rx="160.0" ry="16" style="fill:var(--vp-c-bg-soft);stroke:var(--vp-c-brand-1);stroke-width:1.5"/>
<text x="344" y="248" text-anchor="middle" style="fill:var(--vp-c-text-1);font-size:12px;font-weight:600">Shared database</text>
<rect x="200" y="262" width="132" height="26" rx="13" style="fill:var(--vp-c-brand-soft);stroke:none"/>
<text x="266" y="279" text-anchor="middle" style="fill:var(--vp-c-text-2);font-size:11px">Tenant A (company_id)</text>
<rect x="356" y="262" width="132" height="26" rx="13" style="fill:var(--vp-c-brand-soft);stroke:none"/>
<text x="422" y="279" text-anchor="middle" style="fill:var(--vp-c-text-2);font-size:11px">Tenant B (company_id)</text>
<text x="344" y="308" text-anchor="middle" style="fill:var(--vp-c-text-2);font-size:11px">shared tables scoped by company_id</text>
<path d="M 520 214 L 520 322 A 76.0 13 0 0 0 672 322 L 672 214" style="fill:var(--vp-c-bg-soft);stroke:var(--vp-c-brand-1);stroke-width:1.5"/><ellipse cx="596.0" cy="214" rx="76.0" ry="13" style="fill:var(--vp-c-bg-soft);stroke:var(--vp-c-brand-1);stroke-width:1.5"/>
<text x="596" y="250" text-anchor="middle" style="fill:var(--vp-c-text-1);font-size:12px;font-weight:600">Tenant C database</text>
<text x="596" y="272" text-anchor="middle" style="fill:var(--vp-c-text-2);font-size:11px">dedicated store</text>
<text x="596" y="289" text-anchor="middle" style="fill:var(--vp-c-text-2);font-size:11px">no company_id</text>
<text x="344" y="358" text-anchor="middle" style="fill:var(--vp-c-text-2);font-size:11px">Shared stores can upgrade and move to a dedicated database live with zero downtime</text>
</svg>

### Four database roles

The hybrid SaaS architecture separates platform and store data across four database roles:

| Database | Default name | Purpose |
| --- | --- | --- |
| **Landlord** | `DB_DATABASE` | Central platform records: companies, domains, super admins, subscription plans, invoices, webhooks, landing pages, queues, database move/transfer tracking, and reporting copies (`tenant_orders`, `tenant_customers`, `tenant_products`). |
| **Shared** | `TENANT_SHARED_DATABASE` (`bagisto_tenant_shared`) | Stores for tenants on shared plans. Every tenant table carries a `company_id` column and is isolated by the shared connection. |
| **Tenant (Dedicated)** | `TENANT_DB_PREFIX` + username (`bagisto_tenant_{username}`) | An independent Bagisto database for a tenant on a dedicated plan, with no `company_id` column. |
| **Template** | `TENANT_DB_TEMPLATE` (`bagisto_tenant_template`) | A migrated and seeded reference store copied when provisioning new dedicated databases or importing starting rows into the shared database. |

### Choosing the database mode per plan

Under **Subscription → Plans**, each plan includes an **Architecture** setting with two choices:

- **Shared database (row-level isolation)** — shown to merchants on the pricing page as **Isolation**.
- **Dedicated database per store** — shown to merchants on the pricing page as **Per store**.

A newly registered tenant receives the database mode of the plan chosen during registration, or of the configured trial plan when no paid plan is selected. Tenants created directly by the super admin take the trial plan's mode. By default, the installer seeds **Trial Plan** and **Starter** in **Shared** mode and **Growth** in **Dedicated** mode.

## How the shared database isolates tenants

Shared tenants run Bagisto's standard models and migrations unmodified. Isolation is enforced transparently at the database connection and query-builder layer rather than requiring per-model overrides:

- **Schema preparation (`saas:shared:migrate`)** — runs standard store migrations on the shared database, adds an indexed `company_id` column to every store table (excluding global reference tables such as `countries`, `country_states`, `migrations`, and queue tables), and rebuilds unique keys to include `company_id` so different tenants can independently use the same product SKUs, category slugs, or customer emails.
- **Query-builder scoping** — the shared connection (`SharedMySqlConnection`, `SharedMariaDbConnection`, `SharedPostgresConnection`) uses a custom query builder and SQL grammar (`SharedQueryBuilder`, `ScopesSqlToCompany`) to automatically scope every `SELECT`, `JOIN`, subquery, `UPDATE`, `DELETE`, and `TRUNCATE` to the active `company_id`, and stamps every `INSERT` and `UPSERT` with the tenant's `company_id`.
- **Fail-closed safety (`CompanyScopeMissing`)** — any query against a tenant table on the shared connection without an active tenant context is rejected with `CompanyScopeMissing` instead of returning rows across tenants.
- **Performance optimizations** — expression-based joins (such as `COALESCE` variant joins used in storefront catalog listings) receive a range predicate (`company_id >= N and company_id <= N`) so the query planner reads the company's rows once via hash join, and `product_attribute_values` receives a composite `(product_id, attribute_id)` index.

::: warning Custom code and raw SQL
Because isolation is enforced by the query builder and SQL grammar, custom extensions must use Eloquent or Laravel's query builder. Raw SQL calls such as `DB::select()`, `DB::statement()`, or `DB::unprepared()` against shared store tables bypass query-builder scoping and should not be used without explicit `company_id` handling.
:::

## Isolation beyond the database

Both shared and dedicated tenants are kept apart across all non-database resources:

| Resource | Separation mechanism |
| --- | --- |
| **Cache** | Tenant-specific cache prefixes and directories |
| **Store files** | Isolated `tenants/{username}` folder on configured storage disks (kept identical across shared and dedicated modes) |
| **Sessions** | Cross-tenant session guard rejects sessions started on another tenant domain |
| **Elasticsearch** | Tenant-specific index prefixes (`company_{id}_`) |
| **Queued store jobs** | Dispatching tenant ID travels in the job payload and restores tenant context before execution |
| **Scheduled store commands** | Core store commands run once per active tenant via `saas:tenants:run` |

## Provisioning lifecycle & live progress

When a tenant registers (or is created from the Super Admin panel), provisioning runs asynchronously on the dedicated `provisioning` queue:

1. **Create landlord records** — stores the company, domain, and a pending `tenant_databases` record with the plan's `mode` (`shared` or `isolated`).
2. **Track real-time progress** — the waiting screen (`/company/seed-data`) polls `/company/seed-data/status` via Vue (`v-store-preparing`) and shows the live step and elapsed timer:
   - *Waiting in the queue* (`queued`)
   - *Getting the store template ready* (`template`)
   - *Preparing your database* (`database`) — clones the template database for dedicated stores, or copies template rows under new primary keys and remapped references for shared stores
   - *Copying your store files* (`files`) — copies template media into `tenants/{username}`
   - *Setting up your store* (`store`) — configures channel hostname, owner user, and bundled theme customizations
   - *Opening your store* (`finishing`) — marks the store ready and opens the storefront
3. **Failure recovery** — if provisioning fails, the database record is marked **Failed** with the underlying error message in **Tenants → Tenant Databases** (without exposing internal errors to visitors), where an operator can retry it.

## Live zero-downtime migration (Shared → Dedicated)

A tenant running in the shared database can move to a dedicated database without taking the store offline:

- **When a move starts** — triggered automatically when a shared tenant purchases or is assigned a plan with **Dedicated database per store**, manually from the **Database Placement** button on the tenant or database details page, or via `php artisan saas:shared:move {tenant}`. (A tenant already on a dedicated database who switches to a shared plan stays on their dedicated database.)
- **How it works**:
  1. Creates an empty dedicated database from the template.
  2. Installs database triggers on the shared database to record every insert, update, and delete for that `company_id` into `saas_shared_changes`, and waits for any open transactions from before the triggers to finish.
  3. Copies existing rows table by table in chunks, followed by the captured changes.
  4. Holds incoming requests and jobs briefly (at most `wait_seconds`, default 30 seconds), lets active requests drain (`grace_seconds`), locks the tenant's old shared rows against further writes, applies the final delta, verifies row counts across every table, and atomically switches the tenant's `mode` to `isolated` in the landlord database.
  5. If anything fails before the switch, the tenant stays in the shared database, writes resume, and the temporary target database is dropped.
- **Post-move cleanup** — old rows in the shared database remain write-locked for `TENANT_SHARED_KEEP_DAYS` (default `7` days) before automatic removal by `saas:shared:purge-moved`. From **Database Placement**, operators can click **Keep 7 More Days** or **Delete Old Rows Now**.

::: tip Database permissions for live moves
Live moves require `TRIGGER` privilege on the shared database (and `log_bin_trust_function_creators=1` on MySQL when binary logging is enabled).
:::

## Store data export & import

Authorized operators (with the **Database Exports and Imports** permission) can export and import individual tenant stores directly from the **Export** and **Import** buttons on the tenant or database page, regardless of whether the store is in `shared` or `isolated` mode:

- **Supported formats**:
  - **SQL (`.sql`)** — structured `INSERT` statements per table formatted for the store's database engine.
  - **CSV (`.zip`)** — a `manifest.json` file plus one CSV per table under `tables/`.
- **Safe import pipeline**:
  - Uploaded files are parsed and validated line-by-line by `StoreImporter` and are **never executed directly as raw SQL**.
  - Incoming requests and jobs wait briefly while the swap occurs.
  - Before replacing data, the system automatically takes a **safety backup** (retained for `TENANT_TRANSFER_KEEP_DAYS`, default `7` days) so an administrator can restore the prior state if needed.
  - For shared stores, imported rows are staged under a temporary staging ID, swapped atomically inside a transaction, and the replaced rows are exported to the backup file before deletion.

## Archiving, restoring & billing lifecycle

In the hybrid architecture, tenant deletion is non-destructive by default and coordinated with payment gateways:

1. **Archiving (Soft Delete)** — deleting a tenant from **Tenants → Tenants** moves it to **Tenants → Archived Tenants**, closes storefront/admin access, and **automatically pauses** active recurring billing (**Stripe** sets `pause_collection` to `void`; **PayPal** suspends the recurring profile). **Subscription → Purchased Plans** reflects the subscription as **Paused**. If the gateway cannot be reached, archival aborts safely so billing does not get out of sync.
2. **Restoring** — restoring a tenant from **Tenants → Archived Tenants** (or its database page) runs any missed database migrations, re-opens the store, and **resumes gateway billing**. If a Stripe billing period elapsed while archived, Stripe starts a new cycle immediately (`billing_cycle_anchor=now`).
3. **Permanent Deletion** — opening an archived tenant's database page and clicking **Drop Database** (requiring confirmation by typing the database name) first **cancels** the tenant's Stripe/PayPal subscriptions, then drops the dedicated database (or deletes the tenant's rows from the shared database), deletes `tenants/{username}` storage files, and removes landlord records — freeing the username and domain for reuse.

## Platform-wide reporting, backups & upgrades

- **Cross-tenant reporting** — **Insights**, **Tenants → Products**, **Tenants → Orders**, and **Tenants → Customers** read from synchronized reporting tables in the landlord database (`tenant_products`, `tenant_orders`, `tenant_customers`), rebuilt nightly by `saas:tenants:sync-reports`. This keeps platform reporting fast across both shared and dedicated stores.
- **Backups** — back up the **landlord database**, the **shared database**, every **dedicated tenant database**, and each store's `tenants/{username}` directory. Individual stores can also be exported on demand via the **Export** tool.
- **Upgrades** — run `php artisan migrate --force` (landlord), `php artisan saas:template:build --if-stale` (template), `php artisan saas:tenants:migrate --force` (dedicated stores), and `php artisan saas:shared:migrate --force` (shared database).

## Supported database engines & requirements

- **Bagisto**: v2.5.2
- **PHP**: 8.4 or higher
- **Databases**: MySQL 8.0, MariaDB 10.11, or PostgreSQL 16 (verified on MySQL 8 and PostgreSQL 16), with privileges to create/drop databases and create triggers in the shared database.
- **Web server**: One process per request (`php-fpm`, `mod_php`, or `php artisan serve`). Because the bundled theme suite (`Adornments`, `Breeze`, `Commercia`, `Fashion`) registers per-tenant theme overrides during process boot, persistent-worker runtimes (Laravel Octane, RoadRunner, Swoole, FrankenPHP worker mode) are not supported.

## Frequently asked questions

### Can a tenant start on a shared plan and move to a dedicated database later?

Yes. Upgrading or assigning a tenant to a plan with **Dedicated database per store** automatically triggers a live, zero-downtime migration to its own database. Super admins can also initiate the move manually from **Database Placement**.

### Can a dedicated tenant move back to the shared database?

No. A tenant already on a dedicated database who changes to a shared plan remains in its own dedicated database.

### Do shared tenants and dedicated tenants have identical Bagisto features?

Yes. Both modes run unmodified Bagisto core models, support all product types, use the same `tenants/{username}` file layout, and have access to the same bundled storefront themes gated by their plan.

### Can we export a store from a shared database and import it into a dedicated one (or vice versa)?

Yes. Because **Export** strips the internal `company_id` column in SQL/CSV exports and **Import** remaps IDs cleanly for the target mode, store exports are portable across modes and even across database engines.

For a side-by-side comparison of all three architectures, return to the [architecture comparison](/getting-started/introduction#comparing-the-three-architectures).
