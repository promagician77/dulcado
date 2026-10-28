# Deal to Payout

One static page. No build step, no dependencies, no framework.

## What it is

An interactive model of the commission and payout spine a talent management
agency runs on, built as a portfolio piece for a Senior Zoho Developer
application. Five sections:

1. **Split** - a commission waterfall driven by real controls: deal structure,
   recoverable production, commission base (gross or net), co-manager share,
   non-resident withholding and FX. It balances to the cent, and the masthead
   shows that balance live.
2. **Schema** - which objects belong in CRM, which belong in Creator, and which
   belong in Books, with the reasoning.
3. **Deluge** - three mistakes AI assistants make in Deluge, each checked
   against Zoho's current documentation, with the correct version beside it.
4. **Guardrails** - what a money job needs that a CRM automation does not.
5. **Ship** - the AI-assisted delivery loop, and where AI gets no vote.

All figures are worked-example data. Nothing on the page is a claim about any
real agency's deals, rates or volumes.

## Run locally

```bash
npm run dev          # http://localhost:3000
```

Or open `index.html` directly. It is self-contained.

## Deploy

```bash
npm i -g vercel
vercel --prod
```

Framework preset **Other**, build command none, output directory `.` (root).
