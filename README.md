# pleonar-dev

Static site for **pleonar.dev**, served by a Cloudflare Worker with static assets. Deploys on every push to `main`.

## Layout

```
pleonar-dev/
  public/            <- everything here goes live
    index.html       <- home page (placeholder)
  wrangler.jsonc     <- Worker name + assets folder
  .gitignore
  README.md
```

## URLs

- `public/index.html` serves `/`
- `public/privacy/index.html` serves `/privacy`
- `public/privacy.html` also serves `/privacy`
- Missing pages return a plain 404. Add `public/404.html` for a custom one.
- Defaults need no config. The only routing doc you need is **Workers > Static Assets > Routing**.

## One-time setup (Linux, bash)

1. **Check Node.** Run `node -v`. Wrangler needs a current LTS. If missing or old, install with `nvm` (nvm.sh) or NodeSource, not the stock `apt` package.
2. **Install the CLI in this repo.**
   ```
   cd /home/paull/workshop/pleonar-dev
   npm install -D wrangler
   ```
   `npx wrangler login` is optional. Cloudflare deploys from GitHub, so you never log in from here. On a headless box it fails; use an API token if you ever need a manual deploy.
3. **Test locally.** `npx wrangler dev` serves the site at `http://localhost:8787`. Over SSH, forward the port: `ssh -L 8787:localhost:8787 dev`.
4. **Commit.**
   ```
   git add .
   git commit -m "Initial site"
   ```
5. **Create the GitHub repo.** Go to github.com/new. Name it `pleonar-dev`. Leave README, .gitignore and license **unchecked**. Then:
   ```
   git remote add origin https://github.com/<your-user>/pleonar-dev.git
   git push -u origin main
   ```
6. **Connect Cloudflare to the repo.**
   - Dashboard > **Workers & Pages** > **Create application** > **Import a repository**.
   - Pick `pleonar-dev`, branch `main`.
   - Worker name: `pleonar-dev` (must match `wrangler.jsonc`).
   - Build command: leave blank. Deploy command: `npx wrangler deploy`.
   - Save and deploy.
7. **Attach the domain.**
   - Open the Worker > **Settings** > **Domains & Routes** > **Add** > **Custom domain**.
   - Enter `pleonar.dev`.
   - If it complains about an existing record, go to the domain's **DNS** page. Delete the parked `A`/`AAAA`/`CNAME` record for the root, then retry.
   - Optional: add `www.pleonar.dev` the same way.

## Daily use

1. Put new content in `public/`.
2. `git add . && git commit -m "Describe change" && git push`
3. Cloudflare builds and deploys. Watch it under the Worker > **Deployments**.

## Known risks

- Worker name in Cloudflare must match `name` in `wrangler.jsonc`, or builds fail.
- The old Worker that never deployed may hold the domain. Remove its custom domain first.
- Everything in `public/` is public. Keep secrets out.
- Privacy policy URL must stay stable once the app stores link to it.

## History

- **v0.1.0** (2026-12-19): scaffold with placeholder home page.
