# Era Order System

A self-contained, framework-free order-management + customer-communication
system that replaces WhatsApp-based coordination for a small restaurant.

- **Frontend:** vanilla HTML5 / CSS3 / ES module JavaScript. No build step.
- **Backend:** Supabase (PostgreSQL + Auth + Realtime). No custom server.
- **Deploy:** drag-and-drop to Netlify / Vercel / Cloudflare Pages / GitHub Pages.

## Project layout

```
era-order-system/
├── index.html                 → redirects to /order/
├── order/                     customer-facing pages
│   ├── index.html             menu + cart + checkout (existing Era customer app)
│   ├── status.html            NEW — public live order-status page
│   └── status.js
├── admin/                     staff/admin SPA
│   ├── index.html             shell
│   ├── app.js                 auth gate, role check, router mount
│   ├── router.js              hash-based client-side router
│   ├── realtime.js            Supabase realtime channels + connection status
│   ├── offline-queue.js       localStorage action queue for flaky connections
│   ├── views/
│   │   ├── dashboard.js       live pending queue, sound + browser notifications
│   │   ├── order-detail.js    accept / cancel / complete with confirm modal
│   │   ├── history.js         filters + CSV export
│   │   └── settings.js        business hours, sound, auto-reply templates
│   ├── legacy.html            original single-page staff panel (reference)
│   └── styles.css             dark-mode admin theme (WCAG AA)
├── shared/
│   ├── config.js              SUPABASE_URL + anon key (public)
│   ├── supabase-client.js     single shared client
│   ├── format.js              money / date / status helpers
│   ├── validate.js            input validation (client-side)
│   └── notify.js              toast + chime + browser Notification API
├── supabase/
│   ├── migrations/            reference copy of every SQL migration
│   └── seed.sql               sample menu items for a fresh project
├── .env.example
└── README.md
```

## Setup (5 minutes)

1. **Create the Supabase project** (or reuse the one already connected to Era).
2. **Run the migrations** from `supabase/migrations/` in the SQL editor,
   in order. They add: `customers`, `order_status_history`, `notifications`,
   `admin_settings`, the `accept_order` / `cancel_order` / `complete_order` /
   `get_public_order_status` RPCs, extend `place_order`, and enable realtime.
3. **Paste your keys** into `shared/config.js`:
   ```js
   window.ERA_CONFIG = {
     SUPABASE_URL:      "https://YOUR-PROJECT-REF.supabase.co",
     SUPABASE_ANON_KEY: "sb_publishable_XXXXXXXXXXXX"
   };
   ```
   Both keys are safe in the browser — never put the `service_role` key here.
4. **Grant staff/admin roles** in the `user_roles` table for the accounts
   that should access `/admin/`. Admin-only accounts get an `admin` row,
   staff get a `staff` row.
5. **Serve the folder statically**, e.g.:
   ```bash
   npx serve .
   # or drag the folder onto Netlify / Vercel / Cloudflare Pages
   ```

## Deploy

- **Netlify / Vercel / Cloudflare Pages:** point the site at this folder.
  No build command is required. The included `_redirects`/`vercel.json` are
  unnecessary because every route uses hash-based navigation.
- **GitHub Pages:** commit the folder to a repo, enable Pages on `main`.
- **Custom domain:** whatever your host supports; nothing app-specific.

## URL map

| Path                                    | Who       | What                                        |
| --------------------------------------- | --------- | ------------------------------------------- |
| `/order/`                               | Customers | Menu + cart + checkout                      |
| `/order/status.html?code=ABC123`        | Customers | Live status page (replaces WhatsApp msgs)   |
| `/admin/`                               | Staff/admin | SPA — dashboard, order detail, history, settings |
| `/admin/#/dashboard`                    | Staff/admin | Live pending queue with sound               |
| `/admin/#/orders/ABC123`                | Staff/admin | Order detail + accept/cancel/complete       |
| `/admin/#/history`                      | Staff/admin | Filterable order history + CSV export       |
| `/admin/#/settings`                     | Admin only  | Business hours, sound, auto-reply templates |

## Notifications (in-app for now)

Every status change queues a row in the `notifications` table (`in_app`
channel). The customer sees the message on `status.html`, which:

- Fetches `get_public_order_status(order_code)` — a `SECURITY DEFINER`
  RPC that returns only safe columns.
- Subscribes to realtime `UPDATE`s on `orders` filtered by the code.

The table schema already supports `email` / `sms` channels. To wire an
external provider later, add a small worker (Supabase Edge Function,
Cloudflare Worker, or cron) that drains rows where
`status = 'queued'` and marks them `sent` / `failed`.

## Offline resilience

- The admin panel shows connection status (`online` / `reconnecting` /
  `offline`) via a pill in the top bar.
- Accept/cancel/complete actions taken while offline are stored in
  `localStorage` and replayed in order when the `online` event fires or
  the page reloads.
- **Conflict handling:** every mutation goes through a `SECURITY DEFINER`
  RPC that checks status inside a `SELECT … FOR UPDATE`. If another staff
  member already processed the order, the RPC returns
  `{ success: false, message: 'Order already <status>.' }` and the admin
  panel surfaces it as a toast.

## Trade-offs

- **Hash router over History API** — works on every static host with zero
  redirect config, keeps the ZIP truly drop-in deployable.
- **`localStorage` offline queue vs. IndexedDB / service worker** —
  sufficient for the handful of actions a staff member queues while
  offline; avoids service-worker cache-invalidation pain.
- **Trigger-based history log** — a status change from any source
  (RPC, SQL editor, manual UPDATE) is logged. Never a gap.
- **Single-row `admin_settings`** — simpler than key/value for one location.
  Promote to multi-row keyed by `branch_id` if you scale to multiple.
- **In-app notifications only** — schema is provider-ready; wire Resend /
  Twilio when needed with no schema changes.

## Security

- Row-Level Security is enabled on every new table.
- All state-changing RPCs are `SECURITY DEFINER` and re-check
  `has_role(auth.uid(), 'admin' | 'staff')` internally.
- `service_role` key is NEVER used by any file in this repo.
- Customer status page is anon-callable through one narrow RPC that
  returns a small whitelist of columns.
