# Tenant Management

Tenants are the merchants running stores on your platform. This page covers everything you do to a tenant from the Super Admin panel — register, inspect, edit, sign in as, and remove.

::: info What you'll learn
- How to view and register tenants
- How to read a tenant's insights
- How to edit, impersonate, or delete a tenant
:::

## Viewing tenants

Go to **Tenants → Tenants** to see every tenant on the platform. You can **search**, **filter**, and **paginate** the list to find a store quickly.

<ImagePopup src="/images/tenant-management/super-tenants.png" alt="Tenants list" />

## Registering a tenant

Click **Register Tenant** (or **Create**) in the top right and fill in the form.

<ImagePopup src="/images/tenant-management/super-create-tenant.png" alt="Create Tenant form" />

- **First Name** / **Last Name** — the owner's name.
- **Email** — the address the tenant signs in with.
- **Phone** — a contact number.
- **Organization Name** — the store's business name.
- **User Name** — used to build the tenant's default subdomain.
- **Password** / **Confirm Password** — the tenant's sign-in password.
- **Profile Image** — optional, in PNG or JPG at **110 × 110**.

Select **Save Tenant**. The storefront and admin panel are provisioned automatically.

## Tenant insights

Click the **View** (eye) icon on a tenant row to open a read-only summary of that store — its subscription plan, domain information, counts of attributes, products, categories, and customers, and its address list.

<ImagePopup src="/images/tenant-management/super-tenant-view.png" alt="Tenant insights view" />

From this screen you can also **Assign** a plan, **Cancel Plan**, or **Login As Tenant**. In multi-database and [hybrid](/getting-started/hybrid-architecture) deployments, the tenant view and **Tenants → Tenant Databases** also provide **Database Placement** (to move a shared store to a dedicated database without downtime), **Export** (SQL or CSV), and **Import** (with an automatic pre-import backup).

### Signing in as a tenant

**Login As Tenant** opens that merchant's admin panel as them — useful for support, because you see exactly what the merchant sees.

## Editing a tenant

Click the **Edit** (pencil) icon to change a tenant's details — name, contact, organization, status, profile image, and the **Cname** used for [custom domain mapping](/domains/cname-mapping).

<ImagePopup src="/images/tenant-management/super-edit-tenant.png" alt="Edit Tenant form" />

## Deleting and archiving a tenant

To remove a tenant, use the **Delete** icon on the row and confirm.

- In the **single-database** variant, deleting a tenant removes the store and its records.
- In **multi-database** and **hybrid** deployments, deleting a tenant **archives** it under **Tenants → Archived Tenants** (closing store access, keeping its database and files, and pausing active Stripe/PayPal billing in hybrid mode). An archived tenant can be restored from **Archived Tenants**, or permanently deleted from **Tenants → Tenant Databases** by dropping its database and cancelling its subscription.

::: warning
Permanent deletion cannot be undone. Confirm you have the right tenant before deleting or dropping its database.
:::

::: tip
You can only edit and delete the tenant record itself here. A tenant's own customers, products, and orders are shown read-only under [Tenant Data](/super-admin/tenant-data) — only the merchant manages those.
:::
