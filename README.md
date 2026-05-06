# GPL LLM Gateway

A minimal LiteLLM proxy used by the GPL backend for AI features (win
probability, commentary). Routes a single OpenAI-compatible endpoint to
multiple upstream models with automatic fallback when a free-tier model
rate-limits.

## Models exposed

| Name | Underlying | Notes |
|---|---|---|
| `gemini` | Gemini 2.5 Flash | Primary. Fast, generous free quota. |
| `lite` | Gemini 2.5 Flash Lite | Cheaper Gemini for low-stakes calls. |
| `llama` | Llama 3.3 70B (OpenRouter free) | First fallback. |
| `gpt-oss` | GPT-OSS 120B (OpenRouter free) | Strong reasoning. |
| `hy3` | Tencent Hy3 (OpenRouter free) | Backup. |
| `minimax` | MiniMax M2.5 (OpenRouter free) | Backup. |
| `glm` | Z-AI GLM 4.7 (OpenRouter, paid) | Highest quality. |
| `groq` | Llama 3.3 70B on Groq | Sub-second latency. |
| `groq-fast` | Llama 3.1 8B on Groq | Fastest, lower quality. |

Fallback chain configured in `proxy_config.yaml` — if `gemini` returns a
rate-limit error, the router transparently retries on `llama`, then `gpt-oss`,
then `groq`.

## Deploy to Render (free tier)

1. **Create a new GitHub repo** for this folder, e.g. `Gpl-llm-gateway`, and push.
   ```bash
   git init
   git add .
   git commit -m "initial litellm gateway"
   git remote add origin git@github.com:<your-user>/Gpl-llm-gateway.git
   git push -u origin main
   ```

2. **In Render dashboard**: New + → Web Service → connect the repo.
   - Build command: `pip install -r requirements.txt`
   - Start command: `litellm --config proxy_config.yaml --port $PORT --host 0.0.0.0 --num_workers 1`
   - Health check path: `/health/liveliness`
   - Plan: Free.

   (If you push the included `render.yaml` first and use Render Blueprints, all of the above is set automatically.)

3. **Set environment variables** under the service's Environment tab:

   | Name | Value |
   |---|---|
   | `LITELLM_MASTER_KEY` | Generate a long random string. This is the bearer token your backend will send. |
   | `OPENROUTER_API_KEY` | From [openrouter.ai/keys](https://openrouter.ai/keys). |
   | `GEMINI_API_KEY` | From [aistudio.google.com/apikey](https://aistudio.google.com/apikey). Free. |
   | `GROQ_API_KEY` | From [console.groq.com/keys](https://console.groq.com/keys). Free. |
   | `PYTHONUNBUFFERED` | `1` |

   You don't need every key — set the ones you actually plan to use. Models whose env var is missing will fail at call time and the fallback chain will skip them.

4. **Deploy**. After Render reports "live", smoke-test:
   ```bash
   curl https://your-gateway.onrender.com/health/liveliness
   # { "status": "healthy" ... }

   curl https://your-gateway.onrender.com/chat/completions \
     -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
     -H "Content-Type: application/json" \
     -d '{"model":"gemini","messages":[{"role":"user","content":"hi"}]}'
   ```

5. **Wire to the backend.** On the GPL backend's Render service, set:
   - `AI_GATEWAY_URL` = `https://your-gateway.onrender.com`
   - `AI_GATEWAY_KEY` = the same value as `LITELLM_MASTER_KEY` above

   Backend code already reads these (see `aiService.js`).

## Render free-tier sleep

Just like the scraper, this service sleeps after 15 minutes of inactivity.
Add another cron-job.org ping to `https://your-gateway.onrender.com/health/liveliness`
every 5 minutes to keep it warm.

## Adding more models

Edit `proxy_config.yaml`, push, Render auto-deploys. If a model needs a new
provider key, add a new env var to Render alongside the others.

## Local development

```powershell
$env:LITELLM_MASTER_KEY = "anything-for-local"
$env:OPENROUTER_API_KEY = "<your-key>"
$env:GEMINI_API_KEY = "<your-key>"
litellm --config proxy_config.yaml --port 4000
```
