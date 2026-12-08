# Mothership

Standalone home of the Mothership game — the Magic 8 Ball-like ultimate decider. Ask anything; it prints **1** for yes, **0** for no. No explanation.

This repo holds the game on its own so it can be deployed to its own domain. It is a single static page (`index.html`, plus `og-image.jpg` for link previews). No build step, no server, no dependencies.

## Deploy on GitHub Pages

1. Open this repo on GitHub → **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set **Branch** to `main` and the folder to `/ (root)`, then **Save**.
4. The site goes live at `https://<your-username>.github.io/Mothership/` (allow a few minutes on the first deploy).

## Add a custom domain

1. In **Settings** → **Pages**, under **Custom domain**, enter your domain (e.g. `mothership.example.com`) and **Save**. GitHub writes a `CNAME` file to the repo for you.
2. At your DNS provider, point the domain at GitHub Pages:
   - **Apex domain** (`example.com`): add A records for `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   - **Subdomain** (`mothership.example.com`): add a CNAME record pointing to `<your-username>.github.io`.
3. Back in **Pages**, check **Enforce HTTPS** once the certificate is issued (usually within an hour).

## After the domain is chosen

The link-preview tags in `index.html` are root-relative for now (`og:image` and `twitter:image` point to `/og-image.jpg`, `og:url` points to `/`). Once the domain is set, swap them to absolute URLs with that domain, e.g. `https://mothership.example.com/og-image.jpg` and `https://mothership.example.com/`, so link previews render correctly when the game is shared.
