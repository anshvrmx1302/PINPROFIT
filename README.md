# PinProfit — AI Affiliate Marketing Automation Bot

Fully automated pipeline: **Niche → Research → Product Scrape → Affiliate Link → Pinterest Pin → Auto-Post**

---

## What it does

1. **AI Research** — Claude researches your niche and finds the top 3 products with affiliate programs, commission rates, and Pinterest audience insights
2. **Product Scrape** — Puppeteer opens the Amazon/product page and takes a real screenshot
3. **Affiliate Link Builder** — Auto-builds your tagged affiliate link with UTM tracking
4. **Pin Generator** — Claude writes a high-CTR Pinterest title, description, hashtags, image overlay text
5. **Auto-Post** — Posts the pin directly to your Pinterest board via the Pinterest API

---

## Quick Setup (5 minutes)

### Step 1 — Install dependencies
```bash
cd affiliate-bot
npm install
npx puppeteer browsers install chrome
```

### Step 2 — Set your API keys
```bash
cp .env.example .env
```
Open `.env` and fill in:
```
ANTHROPIC_API_KEY=sk-ant-...
PINTEREST_ACCESS_TOKEN=...
AMAZON_AFFILIATE_TAG=yoursite-20
```

### Step 3 — Start the server
```bash
npm start
```
Open your browser at **http://localhost:3000**

---

## Getting Your API Keys

### Anthropic API Key
1. Go to https://console.anthropic.com/
2. Click **API Keys** → **Create Key**
3. Copy and paste into `.env`

### Pinterest Access Token
1. Go to https://developers.pinterest.com/apps/
2. Click **Create App** → fill in app name and description
3. Request scopes: `pins:write`, `boards:read`, `pins:read`
4. Go to **OAuth** → generate an access token
5. Copy the access token into `.env`

> Pinterest API access may require approval (1–3 business days).
> For instant access, use the manual posting workflow (copy pin content → paste into Pinterest).

### Amazon Affiliate Tag
1. Sign up at https://affiliate-program.amazon.in/ (India) or amazon.com
2. Your tag looks like: `yourname-21`
3. Add it to `.env` as `AMAZON_AFFILIATE_TAG`

---

## Project Structure

```
affiliate-bot/
├── backend/
│   └── server.js          ← Express API + all pipeline logic
├── frontend/
│   └── index.html         ← Full dashboard UI
├── .env.example           ← Copy to .env and fill in keys
├── package.json
└── README.md
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/research` | AI product research |
| POST | `/api/scrape-product` | Puppeteer screenshot |
| POST | `/api/build-link` | Affiliate link builder |
| POST | `/api/generate-pin` | AI pin content |
| POST | `/api/post-to-pinterest` | Post pin via Pinterest API |
| GET  | `/api/pinterest-boards` | List your boards |
| POST | `/api/run-pipeline` | Full pipeline (SSE stream) |

---

## Manual Pinterest Posting (if API not approved)

The tool generates all content ready to copy-paste:
1. Go to https://pinterest.com/pin-creation-tool/
2. Upload the saved screenshot from `/frontend/screenshots/`
3. Paste the pin title, description, hashtags
4. Add your affiliate link as the destination URL
5. Select your board and publish

---

## Deploying to a Server (optional)

To run 24/7 on Railway or Render:

```bash
# Install Railway CLI
npm install -g @railway/cli
railway login
railway init
railway up
```

Set your environment variables in the Railway dashboard.

---

## Troubleshooting

**Puppeteer fails on Linux:**
```bash
sudo apt-get install -y libgbm-dev libasound2 libatk-bridge2.0-0 libgtk-3-0
```

**Pinterest API 403 error:**
- Make sure you requested `pins:write` scope
- Re-generate your access token after scope approval

**Amazon scraping blocked:**
- Amazon sometimes blocks bots. The pipeline falls back to using research data.
- Use a rotating proxy for production use.
