# TeraFetch — TeraBox Direct Downloader

A production-ready, monetizable TeraBox direct link resolver built with React 19 + Vite (frontend) and Express serverless (backend), deployable to Vercel in one click.

---

## 🚀 One-Click Vercel Deployment

### Option A — Deploy Button
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/terafetch)

### Option B — Manual Steps

1. **Fork / push this repo to GitHub**

2. **Go to [vercel.com](https://vercel.com) → New Project → Import your repo**

3. **Set environment variables** (Settings → Environment Variables):

   | Variable | Value | Required |
   |---|---|---|
   | `TERABOX_NDUS` | `Yqp2mv3teHuiwqYivJbbiMmq6UwD6AawScurtnfA` | ✅ |
   | `NODE_ENV` | `production` | ✅ |
   | `COOKIES_JSON` | `["csrfToken=abc; loginedFrom=web"]` | Optional |
   | `PROXY_URL` | `http://user:pass@host:port` | Optional |

4. **Click Deploy** — Vercel will:
   - Run `cd client && npm install && npm run build` → serves static from `client/dist`
   - Deploy `server/index.js` as a serverless function at `/api/*`

---

## 🔐 Adding Real Clerk Authentication

The app ships with a local mock auth (localStorage) that works immediately.  
To upgrade to full Clerk (Google OAuth, magic links, user management):

1. Go to [clerk.com](https://clerk.com) → Create a new Application
2. Add these env vars in Vercel:
   ```
   VITE_CLERK_PUBLISHABLE_KEY=pk_live_xxxx
   CLERK_SECRET_KEY=sk_live_xxxx
   ```
3. In `client/src/App.tsx`, wrap with `<ClerkProvider publishableKey={...}>` and replace `AuthModal` with Clerk's `<SignIn>` / `<SignUp>` components.
4. Install: `cd client && npm install @clerk/clerk-react`

---

## 💻 Local Development

```bash
# 1. Clone
git clone https://github.com/YOUR_USERNAME/terafetch
cd terafetch

# 2. Backend
cd server && npm install
node index.js   # runs on :3001

# 3. Frontend (separate terminal)
cd client && npm install
npm run dev     # runs on :5173, proxies /api → :3001

# 4. Copy .env
cp .env.example .env
# Edit .env with your TERABOX_NDUS
```

---

## 📁 Project Structure

```
terafetch/
├── vercel.json              # Vercel build + routing config
├── .env.example             # All environment variables
├── README.md
├── client/                  # Vite + React 19 + TypeScript + Tailwind
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   ├── index.html
│   └── src/
│       ├── main.tsx
│       ├── App.tsx          # Main app (hero, form, auth, results)
│       ├── index.css        # Glassmorphism + Neumorphism styles
│       ├── components/
│       │   ├── ParticleCanvas.tsx   # Animated particle background
│       │   ├── AuthModal.tsx        # Login / signup modal
│       │   ├── ResultCard.tsx       # Download result card
│       │   └── VideoPlayer.tsx      # HLS.js video preview
│       ├── hooks/
│       │   └── useGuestLimit.ts     # 5 uses/24h guest throttle
│       └── lib/
│           └── auth.ts              # Auth helpers (swap for Clerk)
└── server/
    ├── package.json
    └── index.js             # Express serverless handler
```

---

## ⚙️ Backend API

### `POST /api/download`

**Request:**
```json
{ "url": "https://www.terabox.com/s/1abc123XYZ" }
```

**Response:**
```json
{
  "filename": "movie.mp4",
  "size": "1.24 GB",
  "thumbnail": "https://...",
  "dlink": "https://d.terabox.com/file/...",
  "isVideo": true,
  "fsid": "123456789",
  "cached": false
}
```

**Error codes:**
- `400` — Invalid URL / missing params
- `403` — Link requires TeraBox login
- `404` — Link not found / expired
- `410` — Link deleted
- `429` — Rate limited (10 req/min per IP)
- `502` — TeraBox API error

### `GET /api/health`
Returns cache size + server timestamp.

---

## 💰 Monetization

- **Buy Me a Coffee** button is live in the navbar and footer — replace the URL with your own: `https://buymeacoffee.com/YOUR_USERNAME`
- **PayPal** alternative: replace href with `https://paypal.me/YOUR_USERNAME`
- **Premium plan teaser** card is shown on the homepage — connect a payment gateway (Stripe, Lemon Squeezy) to activate it
- **Ad placement**: Add Google AdSense or Carbon Ads between the input card and the results section

---

## 🛡️ Rate Limits & Caching

| Feature | Value |
|---|---|
| Guest uses per 24h | 5 |
| Rate limit | 10 req / min / IP |
| Cache TTL | 4 hours |
| Max cache entries | 500 |
| Retry attempts | 3 |
| Request timeout | 15s |

---

## 🔧 Environment Variables Reference

| Variable | Description | Default |
|---|---|---|
| `TERABOX_NDUS` | TeraBox session cookie | hardcoded fallback |
| `COOKIES_JSON` | JSON array of extra cookies for rotation | — |
| `PROXY_URL` | HTTP(S) proxy for outbound requests | — |
| `VITE_CLERK_PUBLISHABLE_KEY` | Clerk frontend key | — |
| `CLERK_SECRET_KEY` | Clerk backend key | — |
| `NODE_ENV` | `production` or `development` | `development` |

---

## 📜 License

MIT — use freely, monetize freely. Attribution appreciated but not required.
