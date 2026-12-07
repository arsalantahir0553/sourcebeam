# Sourcebeam web client

The React interface for **Sourcebeam**, a citation-first, multimodal AI workspace. It provides private account access, saved conversations, a reusable PDF knowledge base, private image attachments, streamed Markdown answers, and an evidence drawer with page citations and semantic match scores.

The FastAPI + pgvector backend lives in [arsalantahir0553/sourcebeam-backend](https://github.com/arsalantahir0553/sourcebeam-backend). Its README covers the architecture, security model, evals (retrieval, OWASP LLM security, anti-sycophancy), cost monitoring, memory and full local setup.

Also in this client:

- **Memory and usage** panel: turn long-term memory on or off, see and delete what is remembered, and see today's AI spend against the daily budget plus a 30-day breakdown.
- Answers never load images, so a prompt injection can't leak conversation data through an image URL; links open only when clicked.

## Run locally

```powershell
npm install
Copy-Item .env.example .env
npm run dev
```

The Vite development proxy sends `/api` requests to `http://127.0.0.1:8000`.

## Configuration

`VITE_API_BASE_URL` is optional. Leave it unset to use the same-origin `/api` path through the development or production reverse proxy. Set it only when the API is hosted on a different origin, and add the frontend origin to the backend's `ALLOWED_ORIGINS`.

## Quality checks

```powershell
npm run lint
npm run build
```

## Portfolio highlights

- Incremental NDJSON streaming with cancellation and partial-response recovery
- Conversation and document lifecycle management
- JPEG, PNG, and WebP composer attachments with private previews
- Per-conversation retrieval context with visible active-source state
- Grounded source cards showing PDF name, page, excerpt, and similarity score
- GitHub-flavored Markdown, tables, and copyable code blocks
- Responsive layout, keyboard focus states, reduced-motion support, and accessible status messaging
