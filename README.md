# LexGuard

[![CI](https://github.com/nipun172006/lexguard/actions/workflows/ci.yml/badge.svg)](https://github.com/nipun172006/lexguard/actions/workflows/ci.yml)

AI Rights & Contract Intelligence System

**Live demo:** [https://lexguard-fawn.vercel.app](https://lexguard-fawn.vercel.app)

LexGuard is a hackathon-ready contract intelligence prototype that helps users understand legal and quasi-legal documents before signing. It is not a generic summarizer: it extracts risky clauses, explains practical consequences, maps future obligations, and suggests negotiation questions.

## What It Does

- Analyzes pasted or uploaded legal documents with Gemini.
- Supports PDF, DOCX, TXT, MD, CSV, PNG, JPG/JPEG, and WebP scans.
- Detects risky clauses such as broad IP assignment, automatic renewal, arbitration, indemnity, privacy/data sharing, termination, and liability exposure.
- Produces severity-based risk reports with source excerpts, plain-English explanations, future scenarios, obligation timelines, and negotiation suggestions.
- Includes a transparent methodology panel and legal-awareness disclaimer.
- Keeps a deterministic sample fallback report for demos without an API key.

## Architecture

```text
React + Vite frontend
  -> POST /api/analyze-contract
  -> Express serverless function
  -> Gemini via Vertex AI or the Gemini Developer API
  -> structured JSON risk report
  -> sessionStorage
  -> /report
```

Production runs on Vercel and uses a server-only Gemini API key stored in Vercel's encrypted environment settings. The frontend never uses `VITE_GEMINI_API_KEY` and never receives the key.

## AI Model And Reasoning Workflow

LexGuard uses Gemini, configurable through:

```bash
GEMINI_MODEL=gemini-2.5-flash
```

The backend sends Gemini a structured legal-risk prompt that asks it to:

- extract important clauses
- classify risk categories
- detect hidden liabilities and one-sided obligations
- reason about future real-world consequences
- generate severity labels and confidence scores
- produce negotiation questions and safer wording
- return strict JSON compatible with the report UI

Server-side normalization then clamps scores, normalizes severities, fills safe fallbacks, and keeps the output readable and consistent.

## Local Setup

1. Create a local `.env` file:

```bash
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.5-flash
GEMINI_USE_VERTEX=false
PORT=8787
```

2. Install dependencies:

```bash
npm install
```

3. Run the client and server:

```bash
npm run dev
```

4. Open:

[http://localhost:5173](http://localhost:5173)

## Scripts

```bash
npm run dev      # run Express API and Vite client
npm run build    # build frontend into dist
npm test         # run deterministic analyzer tests
npm start        # run Express server and serve dist if present
```

## Optional Google Cloud Run Deployment

This repo includes a lightweight Dockerfile for Cloud Run.

Recommended deployment flow:

```bash
gcloud auth login
gcloud config set project YOUR_PROJECT_ID
gcloud run deploy lexguard \
  --source . \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GEMINI_MODEL=gemini-2.5-flash,GEMINI_USE_VERTEX=true,GOOGLE_CLOUD_PROJECT=YOUR_PROJECT_ID,GOOGLE_CLOUD_LOCATION=global
```

Enable Vertex AI and grant the Cloud Run service account model access:

```bash
gcloud services enable aiplatform.googleapis.com
gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
  --member="serviceAccount:YOUR_PROJECT_NUMBER-compute@developer.gserviceaccount.com" \
  --role="roles/aiplatform.user"
```

Do not commit `.env` or API keys.

## Vercel Deployment

Vercel serves the Vite build and runs the existing Express API through `api/index.mjs`.

```bash
vercel
vercel env add GEMINI_API_KEY production
vercel env add GEMINI_MODEL production
vercel env add GEMINI_USE_VERTEX production
vercel --prod
```

Use `GEMINI_USE_VERTEX=false` on Vercel. The Gemini API key remains server-side. Because Vercel limits serverless request bodies, uploaded files are capped at 4 MB; pasted-text analysis is unaffected.

## Legal Safety

LexGuard provides legal awareness, not legal advice. It helps identify clauses worth reviewing, but it does not replace a qualified legal professional.

## Privacy And Limitations

- Uploaded documents are processed by the backend and may be sent to the
  configured Gemini service. Do not submit confidential material unless the
  deployment and provider configuration are appropriate for it.
- Model output can miss clauses or misclassify risk. Users should verify every
  finding against the quoted source text and seek professional advice when
  needed.
- The sample fallback is clearly a demo result; it is not an analysis of the
  uploaded document.
