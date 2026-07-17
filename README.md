# jinfusion-edu.github.io

Academic & Programming Coursework Space for **@jinfusion88** — the GitHub Pages
site for the `jinfusion-edu` organization, mapped to **https://edu.jinfusion.dev**.

## Deploy checklist

1. Create the GitHub organization **`jinfusion-edu`** (Your profile → Settings → Organizations → New organization).
2. Inside the org, create a **public** repository named exactly **`jinfusion-edu.github.io`** — the name is what makes it the org's Pages site.
3. Push this folder's contents (`index.html`, `CNAME`, this README) to the `main` branch.
4. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `/ (root)`.
5. The site goes live at `https://jinfusion-edu.github.io` within a minute or two.

## Custom domain (extra credit)

1. The `CNAME` file in this repo root contains exactly: `edu.jinfusion.dev`
2. In Cloudflare (zone `jinfusion.dev`), add one DNS record:

   | Type  | Name  | Target                    | Proxy status         | TTL  |
   |-------|-------|---------------------------|----------------------|------|
   | CNAME | `edu` | `jinfusion-edu.github.io` | DNS only (grey cloud)| Auto |

   Leave every existing record (apex A/CNAME, `www`, all MX/TXT) untouched —
   this only creates the `edu` subdomain.
3. Repo → **Settings → Pages** → Custom domain: `edu.jinfusion.dev` → Save.
   Wait for the DNS check to pass and the TLS certificate to provision
   (usually 5–30 min), then tick **Enforce HTTPS**. `.dev` is an HSTS-preloaded
   TLD, so the site will not load until HTTPS works — this step is mandatory.
4. Optional hardening: org → **Settings → Verified domains** → verify
   `jinfusion.dev` via the TXT record GitHub gives you. This prevents anyone
   else from claiming your subdomains on Pages.
5. Once the certificate is active you may flip the Cloudflare record to
   *Proxied* if you want Cloudflare's CDN in front (SSL/TLS mode must be
   **Full (strict)**). DNS-only is the simplest reliable setup.

After the custom domain is set, `https://jinfusion-edu.github.io` will 301-redirect
to `https://edu.jinfusion.dev` — both submission links keep working.
