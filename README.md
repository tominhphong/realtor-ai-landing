# AutoPostForMe

> AI social-media automation for Vietnamese-American realtors.
> Generate platform-specific listing posts (Facebook · Instagram · Zalo) in Vietnamese, in seconds.

![Live](https://img.shields.io/badge/Live-realtor--ai--landing--teal.vercel.app-22C55E)
![Stack](https://img.shields.io/badge/HTML-Tailwind-38BDF8)
![Stack](https://img.shields.io/badge/Claude_API-Anthropic-D97757)
![Lang](https://img.shields.io/badge/Bilingual-EN_/_VN-A855F7)

🔗 **Live demo:** https://realtor-ai-landing-teal.vercel.app

## The problem

Vietnamese realtors need consistent social presence to win first-time buyers, but writing one good listing post takes 20-30 minutes — multiplied by 5-10 listings per week, it's a part-time job no one has time for.

## The solution

AutoPostForMe takes one listing input (address, beds/baths, photos, price) and generates:

- 🇻🇳 Vietnamese caption tuned for Vietnamese-American buyer pain points (school district, family-room layout, kitchen for big cooking)
- 📘 **Facebook** version — long-form, story-driven
- 📸 **Instagram** version — short, hashtag-rich
- 💬 **Zalo** version — peer-to-peer, casual
- ✉️ **Email blast** version — for past-client sphere

## 30-second demo (workflow)

```mermaid
flowchart LR
    A[Listing input<br/>address + photos + price] --> B[Claude API<br/>per-platform prompts]
    B --> C[FB caption]
    B --> D[IG caption + hashtags]
    B --> E[Zalo message]
    B --> F[Email body]
    C --> G[Realtor reviews + posts]
    D --> G
    E --> G
    F --> G
```

## Stack

- **Frontend:** Vanilla HTML + CSS + JS (mobile-first landing page)
- **AI:** Claude API with per-platform system prompts
- **Hosting:** Vercel
- **Content ops:** Bilingual EN/VN prompt library (`AutoPostForMe_FAQ.xlsx`)

## Setup

```bash
git clone https://github.com/tominhphong/realtor-ai-landing.git
cd realtor-ai-landing
open index.html   # static site, no build
```

## Outcome

- **30 min → 30 sec** per listing post (60× speedup)
- 5 platform-specific variants from one input
- Realtor reviews + posts manually — no autoposting (avoid platform ToS issues)

---

Part of the [Phong To](https://tominhphong.com) realtor AI toolkit. Built with [Claude Code](https://claude.com/claude-code).
