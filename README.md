# Betwixt

Prediction market intelligence. Betwixt pulls live Polymarket data and shows prices, order books and price history, with AI-written insights for each market.

**Live:** https://betwixt-bice.vercel.app

## Features

- Market list with category filters
- Market detail page with outcome prices, stats, order book and a price-history chart
- AI insights for a market, generated server-side with Groq (Llama 3.3 70B)
- Light and dark mode

## Tech stack

Nuxt 4 · Vue 3 · TypeScript · Tailwind CSS · Chart.js · Groq

## Run locally

Set the Groq API key in your environment, then:

```bash
npm install
npm run dev
```
