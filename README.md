
# Blogger ↔️ OpenAI Proxy (Vercel)

A tiny serverless proxy to safely call OpenAI from Blogger/Blogspot without exposing your API key.

## Deploy (Vercel + GitHub)

1. **Create a GitHub repo** and push these files.
2. Go to **Vercel → New Project → Import GitHub repo**.
3. In *Environment Variables* add:
   - `OPENAI_API_KEY` = your OpenAI key
   - `PUBLIC_AUTH_TOKEN` = any long random string (also used in the Blogspot snippet)
   - `ALLOWED_ORIGINS` = `https://your-blog.blogspot.com,https://your-custom-domain.com`
4. Deploy. You'll get a URL like `https://your-project.vercel.app`.

## API

**POST** `/api/chat` with JSON body:
```json
{
  "messages": [{"role":"user","content":"Hello"}],
  "model": "gpt-4o-mini"
}
```
Headers:
- `Content-Type: application/json`
- `X-Auth-Token: <same value as PUBLIC_AUTH_TOKEN>`

Response (non-streaming) mirrors OpenAI's chat response shape.

## Blogger Embed (Frontend)

Add an HTML/JS gadget in Blogger and paste:

```html
<div id="aiBox">
  <textarea id="msg" placeholder="Ask me anything..."></textarea>
  <button id="ask">Ask</button>
  <pre id="out"></pre>
</div>
<script>
const ENDPOINT = "https://your-project.vercel.app/api/chat";
const AUTH = "change-this-to-a-long-random-string"; // same as PUBLIC_AUTH_TOKEN

document.getElementById('ask').onclick = async () => {
  const q = document.getElementById('msg').value.trim();
  if(!q) return;
  const out = document.getElementById('out');
  out.textContent = "Thinking...";
  try {
    const res = await fetch(ENDPOINT, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "X-Auth-Token": AUTH
      },
      body: JSON.stringify({
        model: "gpt-4o-mini",
        messages: [{ role: "user", content: q }]
      })
    });
    if(!res.ok){
      const t = await res.text();
      throw new Error(t || res.statusText);
    }
    const data = await res.json();
    const text = data?.choices?.[0]?.message?.content || "(no content)";
    out.textContent = text;
  } catch (e) {
    out.textContent = "Error: " + e.message;
  }
};
</script>
<style>
#aiBox { max-width: 680px; margin:auto; padding:1rem; border:1px solid #ddd; border-radius:12px; }
#msg { width:100%; min-height:90px; }
#ask { margin-top:.5rem; }
#out { white-space:pre-wrap; background:#f7f7f7; padding:.75rem; border-radius:8px; }
</style>
```

> Tip: You can style this box to match your theme.

## Local dev
```
npm i -g vercel
vercel dev
```
Then POST to `http://localhost:3000/api/chat`.

## Notes
- Never commit your real `OPENAI_API_KEY`. Use `.env` locally and set env vars in Vercel UI.
- This is a minimal non-streaming proxy with basic CORS + a shared token.
- You can add rate limiting, logging, or moderation as needed.
```
