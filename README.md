# Baby Wolf website

Three pages, plain HTML: nothing to install, no build step, loads instantly.

- `index.html`: Home (Baby Wolf Core, $100)
- `garage-wolf.html`: Garage Wolf ($50, or $89 kit with the reader)
- `discord.html`: Join the pack

## Fill these in when they're ready
Search the files for these and swap in the real thing:

| Placeholder | Where | Put in |
|---|---|---|
| `[BUY LINK]` | index.html, garage-wolf.html | your checkout link (Stripe, Gumroad, etc.): also set it as the button's `href` |
| `[KIT BUY LINK]` | garage-wolf.html | checkout link for the $89 Garage Wolf Kit (app + Vgate iCar Pro reader) |
| `[SHIPPING]` | garage-wolf.html | your shipping price or "free shipping" for the kit |
| `[PRICE TBD]` | index.html (Wolf Social card) | Wolf Social's price |
| `[YOUR DISCORD INVITE]` | discord.html | your Discord invite link: also set it as the Join buttons' `href` |
| `[FLEET CONTACT]` | garage-wolf.html | the email or form for truck fleets |
| `Help`, `Terms` | footers | those pages, when you make them |

## Put it online free
### 1. GitHub
Create a new repo (for example `babywolf-site`) and upload everything in this folder (keep the `assets` folder).

### 2. Vercel (one time, about 3 minutes)
1. Go to **vercel.com** → **Sign Up** → **Continue with GitHub**. Pick the free **Hobby** plan.
2. Click **Add New… → Project**.
3. Find `babywolf-site` in the list and click **Import**. (If it's not listed, click the link to adjust GitHub permissions and give Vercel access to that repo.)
4. Leave every setting as it is (Framework: **Other**) and click **Deploy**.
5. In about a minute you get a live link like `babywolf-site.vercel.app`.

From then on, every change you push to GitHub goes live by itself.

### 3. Your own domain (optional)
Vercel → your project → **Settings → Domains** → add your domain, then copy the DNS records Vercel shows into wherever you bought the domain.
