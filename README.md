# 🚀 Giky API Viral Automation Workflows (n8n · ComfyUI · Dify · Postman)

**One Pay-as-You-Go API Key for 103 Live AI Video, Image, Music, Voice & 3D Models — Zero Local GPU, Zero Monthly Subscriptions.**

👉 **[Get Your FREE Giky API Key (20 Starter Credits = $0.20, No Credit Card Required)](https://gikyapi.com/register/?utm_source=github&utm_medium=gikyapi_workflows&utm_campaign=v2)**
👉 **[Browse All 103 Live Models & Exact Per-Run Pricing](https://gikyapi.com/models/?utm_source=github&utm_medium=gikyapi_workflows&utm_campaign=v2)**

---

## What Is Giky API (`gikyapi.com`)?

**Giky API** is a unified cloud API aggregator & hosted MCP server (`https://gikyapi.com/mcp`) that gives creators, automation builders, and developers instant pay-as-you-go access to **103 production AI models** — including **MiniMax H3, Kling 4.0, Seedance 2.5, Wan 3.0, Veo 3.1, Sora 2, Nano Banana 3, Seedream 5 Pro, Suno V5, Udio, Hunyuan 3D 3.1, Tripo 3D, Meshy 3D**, and built-in multi-step workflows — all behind one consistent async REST contract (`POST /v1/tasks` + `GET /v1/tasks/:id`) with `Idempotency-Key` safety.

- **Free starter balance**: Every new account starts with **20 free credits ($0.20)** — enough to run **Wan 3.0 480p video ($0.1786)**, **Nano Banana 3 images ($0.0286)**, **3-Step E-Commerce Product Studio ($0.1400)**, **Suno V5 full songs ($0.0857)**, or **AI Voiceover TTS ($0.0171)** immediately with zero credit card.
- **Pay-as-you-go**: Top up from **$5** (`$1 = 100 credits`), credits never expire.

---

## ⚡ 30-Second Quickstart (How to Get & Paste Your API Key)

1. Sign up free at **[gikyapi.com/register](https://gikyapi.com/register/?utm_source=github&utm_medium=gikyapi_workflows&utm_campaign=v2)**.
2. Go to **Dashboard → API Keys** and click **Create API Key** (`giky_...`).
3. Import any workflow below into **n8n**, **ComfyUI**, **Dify**, or **Postman** and paste your key into the Config node (or set environment variable `GIKY_API_KEY`).

### Built-In Error Guard (Never Guess Why a Run Failed!)
Every single workflow in this repository includes an explicit **API Key Validation Guard** and **HTTP 401 / 402 Error Handler**:
- **`❌ MISSING GIKY API KEY`**: Triggered immediately before calling the API if `giky_api_key` is blank or left as a placeholder.
- **`❌ HTTP 401 Invalid API Key`**: Points directly to Dashboard → API Keys.
- **`⚠️ HTTP 402 Insufficient Credits`**: Lists models that run within free $0.20 credits and links to pay-as-you-go top-up ($5+).

---

## 📦 Included Workflows (100% Validated Against Live `/api/catalog`)

### 1. n8n Ready-to-Import Workflows (`n8n/` — Built-In Nodes Only, Works on n8n Cloud & Self-Hosted!)
| File | What It Builds | Default Run Cost | Runs on Free $0.20? |
| --- | --- | :---: | :---: |
| [`n8n/01-short-form-viral-video-factory-wan3-kling4-seedance25.json`](n8n/01-short-form-viral-video-factory-wan3-kling4-seedance25.json) | Short-Form TikTok/Reels/Shorts Video Factory (`wan-3-0`, 1-click swap to `minimax-h3`/`kling-4-0`/`seedance-2-5`/`sora-2`) | $0.1786 (480p 5s) | ✅ Yes |
| [`n8n/02-veo31-nanobanana3-batch-ad-creative-studio.json`](n8n/02-veo31-nanobanana3-batch-ad-creative-studio.json) | Luxury Ad Creative Generator (`nano-banana-3`, swap to `nano-banana-pro`/`veo-3-1-standard`) | $0.0286 / image | ✅ Yes (6 runs) |
| [`n8n/03-luxury-ecommerce-product-photo-studio-3step.json`](n8n/03-luxury-ecommerce-product-photo-studio-3step.json) | 3-Step E-Commerce Studio: Cutout + Lifestyle Backdrop + Relight (`workflow-ecommerce-pack`) | $0.1400 / SKU | ✅ Yes |
| [`n8n/04-suno-ai-music-and-soundtrack-producer.json`](n8n/04-suno-ai-music-and-soundtrack-producer.json) | Full-Song AI Music & Commercial Soundtrack Producer (`suno` V5) | $0.0857 / song | ✅ Yes (2 songs) |
| [`n8n/05-photo-to-3d-glb-asset-pipeline-hunyuan-tripo.json`](n8n/05-photo-to-3d-glb-asset-pipeline-hunyuan-tripo.json) | Auto Cutout + Watertight `.GLB` 3D Asset Generator (`workflow-photo-to-3d-studio` / `hunyuan-3d` / `tripo-3d`) | $0.4114 / asset | Top-up ($5+) |
| [`n8n/06-talking-head-ugc-video-ad-factory.json`](n8n/06-talking-head-ugc-video-ad-factory.json) | Multilingual AI Voiceover TTS & UGC Talking-Head Ad Factory (`ai-voiceover-tts` / `workflow-ugc-ad`) | $0.0171 / voiceover | ✅ Yes (11 runs) |

Prefer a dedicated n8n node? Install our official npm node: **`npm i n8n-nodes-gikyapi`** (`v1.1.0+`).

### 2. ComfyUI Zero-VRAM Workflows (`comfyui/`)
- Install our official node via ComfyUI Manager or CLI: `comfy node registry-install comfyui-gikyapi`
- Includes 5 validated single-scene & multi-model JSON workflows for **MiniMax H3, Kling 4.0, Seedance 2.5, Wan 3.0, Nano Banana 3, Suno V5, and 3D `.GLB`** on any 4GB/8GB laptop GPU.

### 3. Dify Workflows & OpenAPI Tool (`dify/`)
- Ready-to-import Dify DSL workflows (E-Commerce Studio, AI Video Studio, Photo-to-3D Studio) + OpenAPI 3.1 Custom Tool YAML.

### 4. Postman Collection v2.0 (`postman/`)
- Import `postman/Giky-API.postman_collection.json` — includes built-in Missing-API-Key pre-request check + all 6 runnable viral recipes.

### 5. MCP Server & Agent Skills
- **Hosted MCP**: `https://gikyapi.com/mcp` (Streamable HTTP) or `npx -y @gikyapi/mcp`
- **Agent Skills**: [github.com/GikyAPI/gikyapi-skills](https://github.com/GikyAPI/gikyapi-skills)

---

## License
MIT — Free to clone, remix, and use in commercial client pipelines.
