# PDF → JPG (static)

Convert PDF pages to JPG in your browser. No uploads, no backend.

Open `index.html` directly, or serve via any static host (GitHub Pages, Netlify,
Cloudflare Pages, S3, …).

## Hosting on GitHub Pages
1. Create a repo, push these files to `main`.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)` → Save.
3. Wait ~30 s, then open `https://USERNAME.github.io/REPO/`.

## Limits
Browser-side, so change the constants at the top of `<script>`:
`MAX_MB`, `MAX_FILES`, `MAX_PAGES`, `MAX_PIXELS`, `MAX_NAME_CHARS`.

Big PDFs (100+ pages, 40 MP renders) can be slow or run out of memory on
phones. The 3‑in‑1 ZIPs are built in memory with JSZip.