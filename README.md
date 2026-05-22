# Self-Hosted AI Search Stack (SearXNG + Vane)

A complete, privacy-respecting, AI-powered search engine stack. This setup uses **SearXNG** to privately scrape search results from Google, DuckDuckGo, and Brave, and feeds them into **Vane**—an open-source AI frontend that generates Perplexity-style summaries using large language models (LLMs).

## What This Setup Does
* **Privacy First:** Searches are proxied through your server. Google never sees your IP or search history.
* **AI Summaries:** Connects seamlessly to free cloud LLMs or local models for instant answers with inline citations.
* **Resilient:** Primarily uses Google for search quality, but automatically falls back to Brave and DuckDuckGo if Google temporarily blocks the request.
* **Ready for Cloudflare:** Pre-configured for easy exposure via Cloudflare Zero Trust Tunnels.

---

## Choosing Your AI Provider: Local vs. Cloud

Before finalizing your setup, you must decide how the AI generates your summaries. You have two options:

### Option A: Cloud API (Groq)
Groq utilizes specialized hardware (LPUs) to run open-source models like Llama 3.1 in the cloud.
* **Speed:** Extremely fast (over 800 tokens per second). Feels instantaneous.
* **Hardware:** Requires zero local hardware.
* **Privacy:** Search context is sent out to Groq's servers for processing.
* **Limits:** Subject to Groq's free-tier rate limits (tokens per minute/day).

### Option B: Local API (Ollama)
Ollama runs the AI models entirely on your own local hardware.
* **Speed:** Heavily dependent on your machine. A dedicated, modern GPU will process results very quickly. A CPU-only VM will be slow.
* **Hardware:** Requires a powerful GPU with adequate VRAM, or a server with substantial CPU cores and at least 16GB of RAM.
* **Privacy:** 100% private. Your search data never leaves your local network.
* **Limits:** Unlimited usage. No API restrictions or rate limits.

---

## Prerequisites
* Docker and Docker Compose installed.
* (Optional) A domain name and an active Cloudflare Tunnel.
* (Optional) A free Groq API key OR a local machine running Ollama.

## Step-by-Step Setup

### 1. Clone the Repository
```bash
git clone [https://github.com/hanafytech/searxng-ai-search-stack.git](https://github.com/hanafytech/searxng-ai-search-stack.git)
cd searxng-ai-search-stack
```

### 2. Configure Environment Variables
Copy the example environment file to create your active `.env` file:
```bash
cp .env.example .env
nano .env
```
Update the variables inside `.env`:
* `DOMAIN_NAME`: The URL you intend to use for the raw search engine (e.g., `https://search.yourdomain.com/`). Include the trailing slash.
* `SEARXNG_SECRET`: Generate a secure random string (you can run `openssl rand -hex 32`).

### 3. Create the SearXNG Configuration
Because configuration files contain live preferences, they are not tracked in this repository. You must create the settings file manually:
```bash
mkdir -p searxng
nano searxng/settings.yml
```
Paste the following into `settings.yml`:
```yaml
use_default_settings: true

general:
  instance_name: "Private Search"

search:
  autocomplete: "google"
  formats:
    - html
    - json

engines:
  - name: google
    engine: google
    shortcut: g
    disabled: false
    weight: 10

  - name: duckduckgo
    engine: duckduckgo
    disabled: false
    weight: 5

  - name: brave
    engine: brave
    disabled: false
    weight: 5

  - name: qwant
    engine: qwant
    disabled: true
  - name: wikipedia
    engine: wikipedia
    disabled: true
  - name: wikidata
    engine: wikidata
    disabled: true
```

### 4. Launch the Stack
```bash
docker compose up -d
```

### 5. Network Routing (Cloudflare Tunnels)
If exposing this to the internet via Cloudflare Tunnels, create the following Public Hostname routes pointing to your host server's local IP:
* **Raw Search (SearXNG):** `search.yourdomain.com` -> `HTTP://localhost:8181`
* **AI Search (Vane):** `ai.yourdomain.com` -> `HTTP://localhost:3040`

*If keeping this strictly local, simply access `http://YOUR_LOCAL_IP:3040` in your browser.*

### 6. Finalize AI Setup
Navigate to your Vane frontend (`ai.yourdomain.com` or `IP:3040`) and follow the setup wizard using your preferred path:

**For the Groq (Cloud) Path:**
1. Generate a free API key at `console.groq.com`.
2. In the Vane UI, navigate to Settings > AI Provider.
3. Select **Groq** and enter your API key.
4. Select `llama-3.1-8b-instant` as your Chat Model.
5. Under Embedding Models, select `Transformers - all-MiniLM-L6-v2`.

**For the Ollama (Local) Path:**
1. Ensure Ollama is installed and running on a machine in your network.
2. Download your preferred model by running `ollama run llama3.1:8b` on your host.
3. In the Vane UI, navigate to Settings > AI Provider.
4. Select **Ollama**.
5. Enter your Ollama host's API address (e.g., `http://YOUR_LOCAL_IP:11434`).
6. Enter `llama3.1:8b` as your Chat Model.
7. Under Embedding Models, select `Transformers - all-MiniLM-L6-v2`.

---

## Usage Guidelines

This stack provides two distinct search interfaces. You can choose which one to use based on your needs:

* **Standard Web Search (`search.yourdomain.com`):** Fast, link-based search results. Best used as your browser's default search engine for quick navigation, finding specific websites, or checking simple facts.
* **AI-Powered Search (`ai.yourdomain.com`):** Generates conversational answers with inline citations. Best kept as a bookmark and used for complex research, coding questions, or when you need information summarized.

**Using AI as a Daily Driver:**
You *can* set the Vane AI frontend as your browser's default search engine, but keep in mind that every single query you execute will trigger an API call to your selected LLM. If you are using a free tier like Groq, routing every minor search through Vane will quickly burn through your daily token limits and rate-limit your account.
