# LetsGetDigital — Astro Site

A rebuilt version of letsgetdigital.net using Astro, deployable to Cloudflare Pages.

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:4321

## Build

```bash
npm run build
```

Output goes to `./dist`.

## Deploy to Cloudflare Pages

1. Push this repo to GitHub or GitLab
2. Log into Cloudflare dashboard > Pages > Create application > Connect to Git
3. Framework preset: Astro
4. Build command: `npm run build`
5. Build output directory: `dist`
6. Deploy

## Pages in this build

| URL | File |
|-----|------|
| `/` | `src/pages/index.astro` |
| `/about` | `src/pages/about.astro` |
| `/contact` | `src/pages/contact.astro` |
| `/squarespace-expert-web-designer-torbay-devon` | `src/pages/squarespace-expert-web-designer-torbay-devon.astro` |
| `/seo-expert-torbay` | `src/pages/seo-expert-torbay.astro` |

## Still to do before going live

### 1. Contact form handler
The contact form currently POSTs to `/api/contact` which doesn't exist yet.
Choose one of these approaches:

**Option A — Web3Forms (simplest, free)**
- Sign up at https://web3forms.com
- Get your access key
- In `contact.astro`, change the form's `action` to `https://api.web3forms.com/submit`
- Add `<input type="hidden" name="access_key" value="YOUR_KEY" />`
- Remove the JS fetch block (Web3Forms handles the redirect)

**Option B — Cloudflare Pages Function**
- Create `src/pages/api/contact.ts` as a Cloudflare Function
- Use Mailchannels (free for Cloudflare Workers) to send email
- See: https://developers.cloudflare.com/pages/functions/

### 2. Replace Squarespace image URLs
Images currently reference Squarespace CDN. Download your assets and move them to `public/images/`.

### 3. Add remaining pages
- `/reviews` — pull testimonials from Google or embed Elfsight widget
- `/articles` — set up MDX blog with content collections
- Article pages — migrate from Squarespace blog export

### 4. Testimonials
The testimonials section was excluded (Squarespace embeds these from a block).
Options: hardcode them in a component, use a Google Reviews widget, or add a simple static component.

### 5. Robots.txt and sitemap
Add `src/pages/robots.txt.ts` and enable the Astro sitemap integration:
```bash
npx astro add sitemap
```

## Tech stack

- **Framework**: Astro 4.x (zero JS by default)
- **Styling**: Plain CSS with custom properties
- **Fonts**: Fraunces (headings) + Outfit (body) via Google Fonts
- **Hosting**: Cloudflare Pages (free tier covers this site entirely)
- **CMS**: None yet — content lives in .astro files. Add Keystatic or Decap CMS when ready.
