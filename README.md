# SaaS and payments

How software that serves many businesses from one codebase usually works, and what I have learned building it.

![3 payment providers integrated; 3 languages in one product; 1 codebase for many businesses](metrics.svg)

**My experience:** I built a platform for restaurants to manage orders, stock, reservations and online payments, from the database to production.

**Stack:** Next.js, React, TypeScript, Node.js, PostgreSQL, Supabase, Stripe, MercadoPago, PayPal

## How it usually fits together

```mermaid
flowchart LR
  U[Users] --> A[Web app and API]
  A --> D[(Database, separated by business)]
  A --> P[Payment provider]
  P -- webhook --> A
```

## The main pieces
- **Multi-tenancy:** every business shares the application but can only reach its own data. PostgreSQL can enforce this in the database with row-level security.
- **Roles:** an owner and an employee need different permissions, and the server has to check them, not only the screen.
- **Payments:** the customer pays on the provider's side, and a webhook tells your system what happened.
- **Subscriptions:** plans change, renew, fail and get cancelled. Each case needs a defined result.

## How multi-tenancy works

A **tenant** is one customer of the platform, such as one restaurant or one clinic. Think of an apartment building: everyone shares the structure, but each key opens only one door. In software, the shared part is the code and the servers, and the key is the tenant ID.

Every request follows the same path:

```mermaid
sequenceDiagram
  participant U as User
  participant A as App
  participant D as Database
  U->>A: Open today's orders
  A->>A: Who is this? Check the session
  A->>A: Which business, and what role?
  A->>D: Ask for orders as this user
  D->>D: Keep only rows of their business
  D-->>A: Orders of one business
  A-->>U: Show the page
```

1. **Identify the user** from the session.
2. **Find the business.** It can come from the address (`cafe.example.com`), the URL path or the user's account. Whatever the browser sends is only a request: the server checks that the user belongs to that business.
3. **Check the role.** A cook and an owner of the same business see different things.
4. **Filter in the database too.** If a developer forgets a filter in one query, the database rule still blocks the other businesses' rows.

### Details that are easy to miss
- **Files, cache and background jobs need the tenant too.** A cached page without the business in its key can show one customer's data to another.
- **Admin keys skip the rules.** In Supabase, the service key bypasses row-level security, so it must stay on the server and be used with care.
- **Every table needs an index on the tenant ID**, because almost every query filters by it.
- **One busy customer can slow down the rest.** Limits per business help.
- **Test the separation.** Create two businesses, sign in as the first and try to read and change the second one's data. Every attempt should fail.

## What I have learned
- Decide how to separate each business's data at the start. Adding it later touches everything.
- Verify the signature of every webhook, and expect the same event to arrive more than once.
- The page that says "payment successful" is not proof of payment. The provider's confirmation is.
- Providers solve the same problem with different rules, so keep each one behind a common interface.

## Common choices

| Decision | Option | Good for |
|---|---|---|
| Separating data | Shared tables with a business ID | Many small businesses; simplest to run |
| | One schema per business | Stronger separation, more migrations to manage |
| | One database per business | Strict isolation requirements, highest cost |
| Payments | Page hosted by the provider | Fast start, and card data stays off your server |
| | Embedded payment form | More control over the design, more work |

## Start a project with this stack

```bash
npx create-next-app@latest my-saas --typescript --app
cd my-saas
npm install @supabase/supabase-js stripe
```

Limit each user to their own business in the database (Supabase):

```sql
alter table orders enable row level security;

-- Almost every query filters by business
create index on orders (business_id);

create policy "Members read their own business orders"
on orders for select to authenticated
using (
  business_id in (
    select business_id from members where user_id = (select auth.uid())
  )
);
```

This policy covers reading. Creating, changing and deleting each need their own, and the `members` table needs rules too.

Check the signature before trusting a payment event, in `app/api/webhooks/stripe/route.ts`:

```ts
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(req: Request) {
  const body = await req.text(); // the raw body is needed to verify it
  const signature = req.headers.get("stripe-signature") ?? "";

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!,
    );
  } catch {
    return new Response("Invalid signature", { status: 400 });
  }

  // Save event.id and skip it if it was already processed.
  return Response.json({ received: true });
}
```

## Related posts on my blog
- [5 payment bugs I found in webhooks and subscriptions](https://matias-pozzi.dev/en/blog/payment-integration-bugs)
- [How recurring payments work (and why your bank doesn't run them for you)](https://matias-pozzi.dev/en/blog/how-recurring-payments-work)

## Learn more
- [Next.js: installation](https://nextjs.org/docs/app/getting-started/installation)
- [Supabase: row-level security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [PostgreSQL: row security policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [Microsoft: tenancy models](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models)
- [Stripe: webhooks](https://docs.stripe.com/webhooks)

---
These are general notes from my own experience. The projects behind them are private, so there is no client code, data or names here. More about my work: [matias-pozzi.dev](https://matias-pozzi.dev)
