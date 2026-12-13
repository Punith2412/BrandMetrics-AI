# BrandMetrics AI

![BrandMetrics AI Banner](./assets/brandmetrics-banner.svg)

**Live App:** [https://brand-metrics-ai.vercel.app/](https://brand-metrics-ai.vercel.app/)

**Business Intelligence Brand Kit & Analytics Platform**  
*Business Intelligence Enterprise*

BrandMetrics AI is a production-ready web application that helps professionals, freelancers, and enterprise teams generate complete personal brand assets powered by AI — with built-in analytics, predictive scoring, and operational export tools.

---

## App Preview

![BrandMetrics AI App Preview](./assets/brandmetrics-preview.svg)

---

## Product Overview

BrandMetrics AI combines personal branding copy generation with real data analytics:

- AI-generated brand stories (Professional / Friendly / Bold)
- Multi-platform social ad copy (LinkedIn, Instagram, Facebook, X)
- 60-second elevator pitch + 5-slide pitch deck outline
- Predictive CTR scoring on every ad
- Keyword density, readability, tone profiling & domain detection
- A/B divergence analysis (Metrics vs Narrative)
- Cards view + Spreadsheet (Excel-style) grid view
- One-click PDF Brand Kit + CSV Content Calendar export
- Dark mode, fully responsive, clean enterprise UI

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router) + React 19 + TypeScript |
| Styling | Tailwind CSS + next-themes |
| AI | OpenAI / Anthropic Claude / xAI Grok (with high-quality mock fallback) |
| Analytics | Custom client-side engine (`src/lib/analytics.ts`) |
| PDF Export | html2canvas + jsPDF |
| Deployment | Vercel ([brand-metrics-ai.vercel.app](https://brand-metrics-ai.vercel.app/)) |

---

## Getting Started

```bash
git clone https://github.com/Punith2412/BrandMetrics-AI.git
cd BrandMetrics-AI
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) or visit the live deployment at [https://brand-metrics-ai.vercel.app/](https://brand-metrics-ai.vercel.app/).
