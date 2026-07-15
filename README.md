# QuickInvoice — free invoice generator

A 100% client-side invoice generator. No backend, no dependencies, one HTML file.
Users fill in details, see a live preview, and save a watermark-free PDF via the
browser's print-to-PDF. Data persists in localStorage only.

## Deploy free (GitHub Pages)

```bash
gh auth login
cd ~/quickinvoice
gh repo create quickinvoice --public --source=. --push
gh api repos/{owner}/quickinvoice/pages -X POST -f 'source[branch]=main' -f 'source[path]=/'
```

Site goes live at `https://<your-username>.github.io/quickinvoice/` in ~1 minute.
(Alternatives: Cloudflare Pages or Netlify drop — also free, and let you attach a
custom domain, which you'll want for AdSense.)

## How it makes money

1. **Affiliate links** (fastest): join FreshBooks, QuickBooks, or Wave affiliate
   programs (via Impact/CJ). Add a tasteful "Need recurring invoices and payment
   tracking? Try X" box under the tool. Accounting-software affiliates pay
   $5–$200 per signup.
2. **Google AdSense**: apply once you have a custom domain and some traffic.
   Finance-adjacent keywords have high CPMs.
3. **SEO**: the page already targets "free invoice generator no signup / no
   watermark". Add more landing pages over time (invoice templates by country,
   receipt generator, quote generator) — each is another search entry point.

## Files

- `index.html` — invoice generator (UI, invoice document, print CSS, JS)
- `receipt.html` — receipt maker (same design system, cross-linked for SEO)
- `quote.html` — quote/estimate generator with signature line (funnels to invoice tool)
