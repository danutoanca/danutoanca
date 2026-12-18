## Dan Oancă

I build and run small businesses in Bucharest, and I build the software they run on, mostly by
directing AI agents and holding the result to a strict release process.

**What I work on**

- **[Clawbit](https://clawbit.ro)**: an online marketplace for gadgets, electronics and smart home
  products, running on Shopify Hydrogen and Oxygen. A team of agents handles supplier checks,
  reporting and ad operations; I design the agents and verify their output.
- **[Verascene](https://verascene.ai)**: a custom AI studio for brands. It produces video ads around a
  brand's own AI creator, sets and voice, from selfie style UGC to cinematic camera work.
  What I built for it so far:
  - **verascene.ai**: the studio's site on Next.js and Vercel, with a one question at a time brief
    form (bot checks, rate limits) and password protected screening pages for client previews.
  - **Verascene Studio**: an internal control panel for AI generation. Per project budgets that
    alert at 80% and block at 100%, checked inside a locked database transaction; a model catalog
    with live cost estimates; approvals, takes and a Stop button; full generation history and real
    costs; client viewing links backed by private object storage. Login by email link plus TOTP.
  - **An MCP server inside Studio**: my production agent connects with its own scoped key, so it
    can read briefs and shot lists, ask for approval and start generations without ever holding a
    provider key. Every agent action lands in an append only audit log.
  - **A local production agent**: Claude Code on my Mac, trained through skills and a reference
    library (lighting, lenses, camera movement, editing and color theory) into a specialist that
    plans shots, picks models, runs multi take QC with ffmpeg and records lessons after each project.
- **[danoanca.ro](https://danoanca.ro)**: my real estate business in Bucharest: buyer representation
  and an exclusive portfolio of listings. The site, the CRM and the contract signing flow run on
  Cloudflare Pages, Functions and D1. I automated market prospecting with a Grok based agent that
  handles the WhatsApp outreach, which raised my prospecting output at least sevenfold.

**How I ship**

Every change goes through Dev, Security, Tester and Release, with a review at each step by an
agent that did not write the code, and nothing merges without my approval. The pipeline is public:
[delivery-flow](https://github.com/danutoanca/delivery-flow).

**Stack**: JavaScript and TypeScript, Next.js, Vercel, Postgres, Cloudflare Workers, Pages, D1 and
R2, Shopify Hydrogen, Model Context Protocol, fal, Playwright, GitHub Actions, Claude Code, OpenClaw.

Most of my repositories are private because they hold client and business data.
