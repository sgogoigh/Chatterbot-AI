# Chatterbot-AI — GCP Backend Deployment & Cost Guide

> **Summary:** The `backend/` service cannot run on Vercel (serverless) because it holds `JobStore`, `BuildStore`, and `SessionManager` in process memory (`backend/app_state.py`), runs an in-process LiveKit WebRTC agent (`backend/core/agent_session.py`), persists slide artifacts to local disk, and bundles heavy ML/system dependencies (`torch`, `faster-whisper`, `sentence-transformers`, `piper-tts`, `libreoffice-core`, `poppler-utils`, `tesseract-ocr`, `ffmpeg`).
>
> For **demo use**, **Google Cloud Run (`min-instances=0`, `max-instances=1`, `--no-cpu-throttling`)** is the simplest and cheapest option (**~\$0–\$2/month**). For **24/7 always-on** use, a **Compute Engine VM (`e2-standard-2` or `n2-standard-2`)** is less than half the price of always-on Cloud Run.

---

## 1. Architecture & Constraints

The backend runs as a single container on port `8000` (`backend/Dockerfile`) alongside the Next.js frontend on Vercel and media on LiveKit Cloud:

```
  Browser (Vercel: Next.js) ──HTTPS REST──► GCP (Cloud Run or GCE VM, 1 instance)
         │                                       │
         │ WebRTC                                │ WebRTC (in-process agent)
         └──────────────► LiveKit Cloud ◄────────┘
                                                 │ HTTPS
                                                 ├── Gemini API (primary LLM)
                                                 └── Groq API (fallback LLM)
```

Key codebase constraints shaping the GCP setup:
1. **Exactly one instance (`max-instances=1`):** `JobStore`, `BuildStore`, and `SessionManager` live in memory (`backend/app_state.py`), and `POST /api/sessions` enforces a single global active presentation.
2. **Unthrottled CPU (`--no-cpu-throttling`):** `POST /api/presentations/{job_id}/build` (`202`) and `run_agent_session` run as background `asyncio.Task`s outside individual HTTP request lifetimes.
3. **4–8 GB RAM:** Loading Whisper `small.en` + MiniLM + Silero VAD + Piper + LibreOffice slide rendering can push 4 GB near OOM (`docs/DEPLOYMENT.md` §4.7). **8 GiB** is recommended.
4. **Slow cold start:** `backend/main.py` loads and warms all models in `lifespan` before `uvicorn` serves `/readyz`. A generous startup probe is required.

---

## 2. Monthly Cost Comparison (`us-central1`, 730 hrs/month)

### Compute Options

| Option | Specs | Monthly Cost (On-Demand) | Best For |
|---|---|---|---|
| **Cloud Run (Demo / Scale-to-Zero)** | `min=0, max=1`, 4 vCPU, 8 GiB, CPU always allocated while awake | **~\$0 – \$2/mo** | **Demo / portfolio use.** Free tier covers 240k vCPU-s + 450k GiB-s/mo (~15+ active hrs/mo); ~\$0.32/active hr after. Has 1–2+ min cold start. |
| **GCE `e2-standard-2`** | 2 vCPU, 8 GB RAM + 30 GB disk + static IP | **~\$54/mo** (~\$48.92 VM + ~\$5 disk/IP) | **Best 24/7 value.** No OOM risk; 1-yr CUD drops VM to ~\$35.22/mo. |
| **GCE `n2-standard-2`** | 2 vCPU, 8 GB RAM + 30 GB disk + static IP | **~\$76/mo** (~\$70.90 VM + ~\$5 disk/IP) | **24/7 dedicated CPU.** Steadier real-time STT/TTS latency than E2. |
| **Cloud Run (Always-On)** | `min=1, max=1`, 2 vCPU, 4 GiB | **~\$110 – \$116/mo** | Zero VM ops, though 4 GiB is tight for LibreOffice + Whisper. |
| **Cloud Run (Always-On)** | `min=1, max=1`, 2 vCPU, 8 GiB | **~\$131 – \$137/mo** | Zero VM ops with safe 8 GiB RAM (`\$0.000018/vCPU-s` + `\$0.000002/GiB-s`, \$0/req). |

### Supporting GCP & External Costs
- **Artifact Registry:** ~\$0.30–\$0.50/month for a ~3–5 GB Docker image (after 0.5 GB free tier).
- **Cloud Build:** Free tier covers 120 build-minutes/day (~\$0 for occasional deploys).
- **Secret Manager:** 6 active secret versions free/month (covers all 5 keys at \$0).
- **Network Egress:** 1 GB/month free, then ~\$0.085–\$0.12/GB (minimal for JSON, slide PNGs, and outbound audio).
- **External APIs:** LiveKit Cloud participant minutes + Gemini / Groq API token usage.

---

## 3. Demo Deployment Plan (Cloud Run, Scale-to-Zero)

### Prerequisites
- [Google Cloud CLI (`gcloud`)](https://cloud.google.com/sdk/docs/install) installed and authenticated (`gcloud auth login`).
- Billing enabled on your GCP project (required even if usage stays within the free tier).
- Values from `.env`: `GEMINI_API_KEY`, `GROQ_API_KEY`, `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`.

### Step 1: Enable APIs & Build/Push the Docker Image
`backend/Dockerfile` already installs system dependencies and prefetches Whisper, MiniLM, and Piper models into `/models`.

```bash
export PROJECT_ID="your-gcp-project-id"
export REGION="us-central1"
export IMAGE="$REGION-docker.pkg.dev/$PROJECT_ID/chatterbot/backend:latest"

gcloud config set project $PROJECT_ID
gcloud services enable \
  artifactregistry.googleapis.com \
  run.googleapis.com \
  secretmanager.googleapis.com \
  cloudbuild.googleapis.com

# Create Artifact Registry repository (one-time)
gcloud artifacts repositories create chatterbot \
  --repository-format=docker \
  --location=$REGION

# Build and push from backend/
gcloud builds submit ./backend --tag $IMAGE
```

### Step 2: Store Secrets in Secret Manager
```bash
for NAME in GEMINI_API_KEY GROQ_API_KEY LIVEKIT_URL LIVEKIT_API_KEY LIVEKIT_API_SECRET; do
  gcloud secrets create $NAME --replication-policy="automatic" || true
done

# Populate each secret (do not commit keys to git):
printf "YOUR_GEMINI_KEY"     | gcloud secrets versions add GEMINI_API_KEY --data-file=-
printf "YOUR_GROQ_KEY"       | gcloud secrets versions add GROQ_API_KEY --data-file=-
printf "wss://..."           | gcloud secrets versions add LIVEKIT_URL --data-file=-
printf "YOUR_LIVEKIT_KEY"    | gcloud secrets versions add LIVEKIT_API_KEY --data-file=-
printf "YOUR_LIVEKIT_SECRET" | gcloud secrets versions add LIVEKIT_API_SECRET --data-file=-
```

### Step 3: Deploy to Cloud Run
```bash
gcloud run deploy chatterbot-backend \
  --image=$IMAGE \
  --region=$REGION \
  --port=8000 \
  --cpu=4 \
  --memory=8Gi \
  --min-instances=0 \
  --max-instances=1 \
  --no-cpu-throttling \
  --cpu-boost \
  --timeout=300 \
  --allow-unauthenticated \
  --set-env-vars="CB_LLM_PRIMARY=gemini,CB_TTS_BACKEND=piper,CB_LOG_LEVEL=INFO" \
  --set-secrets="GEMINI_API_KEY=GEMINI_API_KEY:latest,GROQ_API_KEY=GROQ_API_KEY:latest,LIVEKIT_URL=LIVEKIT_URL:latest,LIVEKIT_API_KEY=LIVEKIT_API_KEY:latest,LIVEKIT_API_SECRET=LIVEKIT_API_SECRET:latest"
```

### Step 4: Configure the Startup Probe
Because models load and warm up before `uvicorn` starts listening, configure the **Startup Probe** in **Cloud Run Console → Edit & Deploy New Revision → Containers → Health checks**:
- **Probe type:** HTTP `GET`
- **Path:** `/readyz`
- **Port:** `8000`
- **Initial delay:** `20s`
- **Period:** `10s`
- **Timeout:** `5s`
- **Failure threshold:** `18` (allows up to ~3 minutes for model warmup on cold start)

### Step 5: Connect the Vercel Frontend
1. Copy the Cloud Run service URL (e.g. `https://chatterbot-backend-xxxx-uc.a.run.app`).
2. Verify `/healthz` and `/readyz` return `200`.
3. In Vercel (`frontend/`), set `NEXT_PUBLIC_API_BASE` to the Cloud Run URL (no trailing slash) and **redeploy** (Next.js inlines `NEXT_PUBLIC_*` at build time).

---

## 4. Demo Operations & Gotchas

- **Pre-demo warm-up:** Since `min-instances=0` scales to zero after ~15 minutes of inactivity, hit `https://<your-cloud-run-url>/readyz` **1–2 minutes before starting a live demo** so models are loaded before you upload a `.pptx`.
- **During a live session:** Frontend polling (`/build/status` and `/sessions/{id}/status`) plus `--no-cpu-throttling` keeps the container awake and the LiveKit agent unthrottled until the demo ends.
- **Clean slate on cold start:** `backend/main.py` clears `data/jobs/` on startup, so uploaded decks do not persist across scale-to-zero restarts.
- **Before sharing publicly:**
  - Tighten `allow_origins=["*"]` in `backend/main.py` to your Vercel domain.
  - Add authentication (anyone with the backend URL can trigger Gemini/Groq builds and LiveKit rooms).
  - Set budget alerts in GCP Billing, Google AI Studio, Groq, and LiveKit Cloud.

---

## 5. Alternative: Always-On Compute Engine VM (If Upgrading Later)

If you later need 24/7 availability without cold starts, switching from Cloud Run to a single GCE VM (`e2-standard-2` or `n2-standard-2`, 8 GB RAM) cuts monthly cost by more than half vs. always-on Cloud Run:

1. Create an `ubuntu-2404-lts-amd64` VM with `30GB` disk and firewall rules for TCP `80` and `443`.
2. Install `docker.io` and `caddy` (Caddy provides automatic HTTPS, required by the Vercel frontend).
3. Run the Artifact Registry image locally on `127.0.0.1:8000:8000` with `--restart unless-stopped` and the same env vars/secrets.
4. Configure Caddy to `reverse_proxy localhost:8000` for your domain (or `<vm-ip>.sslip.io`).
