# Baby Wolf website

Plain HTML pages: nothing to install, no build step, loads instantly.

- `index.html`: Home (Baby Wolf Core, $100), now with "The Math" savings section
- `garage-wolf.html`: Garage Wolf ($50, or $89 kit with the reader)
- `reviews.html`: 30-second Garage Wolf reviews (NEW)
- `join.html`: the waitlist + pack ladder (NEW)
- `spot.html`: "You're #47 in line" + share buttons (NEW)
- `discord.html`: Join the pack
- `404.html`: page-not-found
- `reviews/`: your review videos go here (NEW)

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
| `[WAITLIST FORM ACTION]` | join.html | the address your signup service gives you (see "The waitlist" below) |
| `[COUNT]` | join.html | how many people are in line (a real number) |
| `[RULES LINK]` | join.html, spot.html | the giveaway rules page (have Jasmine look it over first) |
| `[YOUR THANK-YOU]` | reviews.html | what people get for filming a review (for example: Garage Wolf free) |
| `[SIGNUP LINK]` | reviews.html | where people sign up for a free scan on camera (a form, or `mailto:you@email.com`) |

## The waitlist
- `join.html` sends the email (and a friend's invite code, if they came from a share link) to `[WAITLIST FORM ACTION]`.
- `spot.html` shows a person's spot and share buttons. Your signup service sends them there like this:
  `spot.html?spot=47&code=K7Q2&friends=2`
- The share buttons (Text, WhatsApp, Facebook, Email, Copy) already work. Counting referrals needs the small
  Cloudflare backend, which is the next build. Until then you can point the form at any form service to collect emails.

## Adding a 30-second review
1. Export the video tall (9:16), 720p, under about 15 MB, as an **mp4**. Name it simply, like `review-1.mp4`.
2. Put it in the `reviews` folder.
3. Open `reviews.html`, scroll to the bottom, and add one line to the list (copy the example and take off the `//`):
   `{ file: "review-1.mp4", name: "Dee", car: "2015 Honda Accord", found: "Loose gas cap, not the engine", kept: "$150" },`
4. Upload to GitHub. With no reviews in the list, the page shows "First reviews are being filmed."

### Filming a good 30 seconds
| Time | What to show |
|---|---|
| 0–5 s | Them by their car: "This is my [car], the light came on." |
| 5–15 s | Plug in the reader, tap **Scan my car**, close-up of the phone screen |
| 15–25 s | What Garage Wolf said, and what a shop wanted to charge |
| 25–30 s | Their verdict in their own words. End on the Garage Wolf screen |

- Hold the phone tall, face the light, and get the screen close enough to read.
- Keep license plates and street numbers out of the shot. First names only.
- Get a written OK before you post anyone (a simple release; Jasmine can give you one).
- Never coach a fake reaction. Real beats polished.

## Put it online free
Your site is already live on Cloudflare Pages (babywolf-site.pages.dev). If Pages is connected to your GitHub repo,
just upload these files to the repo and it updates by itself. The Vercel steps below are the other free option.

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
