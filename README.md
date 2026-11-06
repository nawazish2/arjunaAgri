# Arjuna Agri

An AI farming assistant for Indian farmers. Check your soil, spot crop disease from a photo, plan irrigation and compare crop profits, all in one web app.

**[Live demo → arjuna-agri.vercel.app](https://arjuna-agri.vercel.app)**

Built by a team of 4 at the **Hack-N-Win 3.0** hackathon (Agriculture & AgriTech theme).

![Arjuna Agri home page](docs/screenshot.png)

## What it does

| Tool | How it helps |
|---|---|
| **Soil analysis** (AI) | Enter NPK, pH and moisture, or upload a soil report as a photo or PDF. AI reads the report and recommends crops, expected yield, costs and a soil correction plan. |
| **Disease detection** (AI) | Upload a photo of a plant. AI names the disease, rates how severe it is, and lists what to do now. |
| **Voice assistant** (AI) | Ask farming questions out loud and hear the answer. |
| Fertilizer calculator | Urea, DAP, MOP and SSP quantities and cost for common crops. |
| Irrigation scheduler | When to water, by crop and sowing date, with the critical stages marked. |
| Yield & ROI predictor | Compares profit, cost and break-even across crops. |
| Expense tracker, crop calendar, market & schemes | Day-to-day farm planning in one place. |

The app works in more than one language and is installable on a phone (PWA).

## How the AI works

All AI calls go through one module, [`lib/gemini.ts`](lib/gemini.ts):

- **Text answers use Groq** (Llama 3.3 70B) because it is fast and has a generous free tier.
- **If Groq hits its rate limit, the app falls back to Gemini automatically**, so the farmer still gets an answer.
- **Images go to Gemini**, which reads crop photos and soil reports.
- **Gemini API keys rotate** when one runs out of quota.
- **Answers are cached for 24 hours.** Soil values are rounded first, so similar soil reports reuse the same answer instead of calling the AI again.

The API routes that use it are in [`app/api/`](app/api): `crop-recommend`, `disease-detect`, `extract-soil` and `voice-chat`.

## Built with

Next.js · React · TypeScript · Tailwind CSS · Groq · Gemini API · Supabase · Chart.js · jsPDF

## Run it locally

```bash
git clone https://github.com/nawazish2/arjunaAgri.git
cd arjunaAgri
npm install --legacy-peer-deps
```

Create `.env.local`:

```env
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
# optional: extra Gemini keys used when the first runs out of quota
GEMINI_API_KEY_2=
GEMINI_API_KEY_3=
# optional: without these, farmer data is kept in the browser instead
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Then:

```bash
npm run dev   # http://localhost:3000
```

## More

- [Full feature guide, database schema and demo flow](docs/FEATURES.md)
- [Technical documentation](docs/DOCUMENTATION.md)
