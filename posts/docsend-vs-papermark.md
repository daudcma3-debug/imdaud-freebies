# Data Rooms: DocSend vs Papermark (paid vs free)

**Prices as of 29 Nov 2026**, taken from each company's official pricing page. Always re-check before you buy.

For finance teams sharing board packs, investor updates and due-diligence files, both tools show who opened each file and how long they spent on every page.

## The plans

| Tool | Plan | Price (as of 29 Nov 2026) | Users | Data rooms |
|---|---|---|---|---|
| DocSend | Personal | $10 per user / month | 1 | No |
| DocSend | Standard | $45 per user / month | 1 | No |
| DocSend | Advanced | $150 / month | 3 | Lightweight data rooms (Spaces) |
| DocSend | Advanced Data Rooms | $180 / month | 3 | Full data rooms + audit log |
| Papermark | Free | €0 | 1 | No |
| Papermark | Pro | €24 / month | 1 | No |
| Papermark | Business | €59 / month (+€20 per extra member) | 3 | No |
| Papermark | Data Rooms | €99 / month (+€33 per extra member) | 3 | Unlimited data rooms |

Billing notes: DocSend's page does not show a monthly/annual toggle. Papermark's page has a Monthly/Annually toggle ("Save up to 35%") and its calculator labels the €59 Business price "billed yearly", so monthly billing costs more.

## Free plan vs free trial

- **DocSend:** no free plan. "Get Started Free" trials; the FAQ offers a 14-day trial of Advanced Data Rooms. Unlimited visitors are not available on trials.
- **Papermark Free:** €0, no credit card. 1 member, 50 links, 50 documents, unlimited visitors, page-by-page analytics, document sharing controls. Data Rooms plan has a 7-day free trial.

## Tracking and controls

| Control | DocSend | Papermark |
|---|---|---|
| Page-by-page analytics | All plans (document level on Personal) | All plans, including Free |
| Email verification, allow/block list | Advanced and above | Business and above |
| Dynamic watermark, NDA before access | Advanced and above | Data Rooms plan |
| Data room analytics | Advanced Data Rooms | Data Rooms plan |
| Screenshot protection | Not listed | Business and above |

## Hosting and licence, in plain words

- **DocSend** is a hosted product from Dropbox. You can't self-host it.
- **Papermark** runs as a hosted app, or you can run the code yourself from [github.com/papermark/papermark](https://github.com/papermark/papermark). The core code is AGPLv3 (if you change it and offer it to others over a network, you must share your changes). An `ee/` folder sits alongside it for enterprise features. Self-hosting needs Node.js 18.17+, PostgreSQL, blob storage (S3 or Vercel Blob) and Resend for email. Papermark offers support for self-hosting under its enterprise plan.
- Repo checked 29 Nov 2026: public, 9k+ stars, not archived, last push 28 Aug 2026.

## Who should pick which

- **DocSend:** teams already on Dropbox, or raising money from investors who expect DocSend links.
- **Papermark:** startups, CFOs and advisers who want view tracking and data rooms without per-user pricing, or an IT team that wants to self-host.

## Data room controls for finance teams (whichever tool you pick)

1. **NDA before access.** Gate the room behind an agreement, not just a link.
2. **Watermark every page** with the viewer's email, so a leaked page can be traced.
3. **Review access weekly.** Who has the link, who opened what, and who should be removed.
4. **Revoke after the deal.** Expire links and close the room when the deal closes or dies.

## Links

- DocSend pricing: https://www.docsend.com/pricing/
- Papermark pricing: https://www.papermark.com/pricing
- Papermark code: https://github.com/papermark/papermark

Sources: docsend.com/pricing and papermark.com/pricing (read 29 Nov 2026); github.com/papermark/papermark (checked 29 Nov 2026). Credit: the Papermark team and contributors. This page is an independent comparison; neither company is affiliated with it.

---
By Abu Daud, CMA · WhatsApp +966 57 561 5384 · Instagram @imdaud
