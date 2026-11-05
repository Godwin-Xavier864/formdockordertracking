# Order Tracking Page

A standalone, self-contained HTML page for customers to track their shipment status.  
Designed to be hosted on a **dedicated subdomain** (e.g. `track.yourstore.com`).

---

## Files

```
order-tracking/
└── index.html      ← The entire app (single file, no build needed)
```

---

## Setup

### 1. Set your API base URL

Open `index.html` and find this line near the top of the `<script>` block:

```js
const API_BASE = 'https://your-backend-domain.com'; // ← CHANGE THIS
```

Replace with your actual backend URL, e.g.:

```js
const API_BASE = 'https://api.mystore.com';
```

---

### 2. Deploy

Since this is a single static HTML file, you can host it anywhere:

| Platform | How |
|----------|-----|
| **Nginx** | Copy `index.html` to your web root, configure subdomain |
| **Netlify** | Drag & drop the `order-tracking/` folder |
| **Vercel** | `vercel deploy` from this folder |
| **GitHub Pages** | Push to a `gh-pages` branch |
| **Any VPS** | `scp index.html user@server:/var/www/track/` |

---

### 3. Configure your subdomain DNS

Point your subdomain (e.g. `track.yourstore.com`) to the hosting server's IP.

---

### 4. CORS — allow your subdomain on the backend

In your Django backend's `settings.py`, add the tracking subdomain to `CORS_ALLOWED_ORIGINS`:

```python
CORS_ALLOWED_ORIGINS = [
    "https://track.yourstore.com",
    # ... existing origins
]
```

---

## How tracking links work

When a merchant clicks **"Copy Buyer Tracking Link"** in the dashboard, the link format is:

```
https://track.yourstore.com/<tracking_token>
```

The page reads the UUID from the URL path automatically and fetches:

```
GET {API_BASE}/api/public/orders/track/<tracking_token>/
```

No login or API key required — the endpoint is public.

---

## URL formats supported

| URL format | Works? |
|---|---|
| `track.domain.com/550e8400-e29b-41d4-a716-446655440000` | Yes |
| `track.domain.com/orders/track/550e8400-e29b-41d4-a716-446655440000` | Yes |
| `track.domain.com/?token=550e8400-e29b-41d4-a716-446655440000` | Yes |
| `track.domain.com/` (manual paste) | Yes |

---

## Features

- **FormDock UI Theme** — Clean modern design matching FormDock frontend (Inter / Plus Jakarta Sans, FormDock brand orange, clean surface cards)
- **Professional SVG Iconography** — Crisp vector icons throughout, zero emojis
- **Order Details** — Product, quantity, amount paid, buyer name, shipping address
- **Carrier Logistics** — AWB tracking ID with one-click copy, carrier provider, dispatch status
- **Interactive Stepper Timeline** — Dynamic shipment milestone tracking with visual progress
- **Order Actions** — Refresh status, confirm delivery receipt, or cancel pending orders
- **Toast Notifications** — Smooth contextual feedback for user actions
- **Fully Responsive** — Optimized layout for mobile, tablet, and desktop
- **Shareable Token URLs** — Automatically detects tokens from path segments or query parameters
- **Zero Dependencies** — Pure static HTML/CSS/JS, no build step or node_modules needed
