# kce_bot

Single-file AI chat app (`index.html`) with Gemini/Groq chat, file attachments, image generation, a client-side RAG knowledge base, and live Google Search grounding. The original file is kept untouched as `main`.

## Run

```powershell
python -m http.server 5174 --bind 127.0.0.1
```

Then open http://127.0.0.1:5174

If port 5173 is already taken on your machine, 5174 works the same way.

## Features

- Streaming chat with **Gemini** or **Groq**, with markdown, copy, timestamps, and auto-scroll.
- **Live web mode:** toggle **Live** to ground answers with Google Search (Gemini grounding) for current news/prices/weather/scores, with source links. Live always uses Gemini grounding, even when Groq is selected for normal chat.
- **Browser search (no API key):** click **Browser** to open the typed question in a new browser tab with Google results. Every user question also gets a **Search in browser** link.
- Attach images/PDFs/text files to a message (button, drag-and-drop, or paste), up to 8 files / 10 MB each.
- Image generation with a model picker, aspect ratio, and 1K/2K size controls.
- **RAG (knowledge base):** add your documents/notes, and the app retrieves the most relevant chunks locally to ground chat answers on them (with cited source names).
- Keys are stored in the browser only (`localStorage`); nothing is hardcoded.

## RAG (knowledge base)

Click the **book icon** in the header (or “Use my documents”) to open the Knowledge base panel.

- **Add files:** `.txt`, `.md`, `.csv`, `.json`, `.log`, `.html`, `.xml`, `.pdf` (PDF text extraction uses pdf.js from CDN when available). Max 2 MB per file for indexing.
- **Add text:** paste notes/snippets directly.
- **How it works:** files are split into overlapping chunks and indexed locally. For each chat question, the app scores chunks by lexical relevance, picks the top matches, and injects them into the Gemini prompt with source labels. The answer shows which sources were used.
- **Privacy/scope:** indexing and retrieval run in your browser. Retrieved excerpts (and your question) are sent to Gemini only when you send a chat message. The index is saved in `localStorage` (up to the browser quota) and restored on reload; use **Clear** to remove it.
- RAG applies to **chat** mode. Image generation and message attachments still work as before.

## Image generation

Images use [Pollinations](https://pollinations.ai):

| Setup | Endpoint | Limits |
| --- | --- | --- |
| No key | `image.pollinations.ai` | ~1 image per 45s per IP, free models only |
| `sk_...` key | `gen.pollinations.ai` | Keyed limits, free + paid models |

Get a free key at <https://enter.pollinations.ai/keys>, then paste it under the key icon → **Pollinations key — images**. You can also log in from a terminal:

```powershell
npx @pollinations/cli auth login --no-browser
```

Approve the link it prints, then copy the key it returns into Settings.

### Models

Free models: `flux` (FLUX Schnell), `z-image-turbo`, `flux-2-flex`, `klein`, `kontext`.
Paid models (need a key with credits): Nano Banana 3 / 2.1, 3.1 Flash Lite Image, FLUX.3.1 Image.

### Troubleshooting

- **"A valid API key is required"** means a non-key value was stored as the image key (for example a model name). The app validates `sk_` keys on save, drops invalid stored values, and retries on the free endpoint automatically.
- Keys must start with `sk_`. `pk_` app keys and model names are rejected by the image API.

## Browser search (no API)

Click **Browser** in the composer, or the **Search in browser (no key)** starter chip, to open search results for the current question in a new tab. Every user message also has a **Search in browser** link.

This is a plain browser link (`https://www.google.com/search?q=...`), so it needs no API key and makes no model/API request. The app does not read or summarize the results page automatically; the browser displays it for you. Use **Live** above when you want the model itself to answer from grounded web sources.

## Chat / Live web data

Under the key icon, choose a **chat provider**:

- **Gemini** (`gemini-2.5-flash`): add a key from [Google AI Studio](https://aistudio.google.com/apikey).
- **Groq**: add a key (`gsk_...`) from [Groq Console](https://console.groq.com/keys) and pick a model (Llama 3.3 70B, Llama 3.1 8B, GPT OSS 120B/20B, Qwen3.8 27B).

Both providers stream responses and support attachments and RAG context. Stored provider, model, and keys live only in `localStorage`; nothing is hardcoded.

- **Live mode** sends the chat request with Gemini Google Search grounding (`google_search` tool), so responses can use current web results.
- Live mode always uses Gemini grounding. If Groq is selected for normal chat, a Gemini key is still required when Live is on.
- When grounding is returned, the message shows a **Live web data** badge, clickable source links, and the search queries used.
- Live mode is for chat; image generation mode is separate. RAG context and Live mode can be used together.

## Notes

- History is trimmed to the last 20 messages to keep token usage bounded.
- For public deployment, restrict keys by HTTP referrer or move calls behind a small backend proxy. A key used directly in a browser is always visible to that user.
