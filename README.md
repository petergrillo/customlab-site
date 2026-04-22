# CustomLab

Landing site for `customlab.io`. Static site, hosted on GitHub Pages.

---

## Deploy (one-time)

### 1. Clean up and push to GitHub

Open Terminal, `cd` into this folder, and run:

```bash
# Wipe any stale git state (safe — first time only)
rm -rf .git

# Initialize fresh and commit everything
git init
git branch -M main
git add .
git commit -m "Initial site"

# Create the repo on GitHub, then link + push:
git remote add origin https://github.com/<your-username>/customlab-site.git
git push -u origin main
```

If you don't have the `gh` CLI, create the empty repo first at
<https://github.com/new> — public, no README, no .gitignore, no license.

If you do have `gh` CLI:

```bash
gh repo create customlab-site --public --source=. --remote=origin --push
```

### 2. Turn on GitHub Pages

Repo → **Settings** → **Pages**:

- **Source**: *Deploy from a branch*
- **Branch**: `main` · Folder: `/ (root)` → **Save**

First build takes ~30 seconds. Your site will be live at
`https://<your-username>.github.io/customlab-site/` temporarily.

### 3. Point `customlab.io` at the site

Still in **Settings → Pages**, under **Custom domain**, enter:

```
customlab.io
```

Save. GitHub reads the `CNAME` file in the repo and waits for DNS to match.

Now go to your domain registrar's DNS settings (Namecheap / Cloudflare /
GoDaddy / Porkbun / wherever you registered `customlab.io`).

**Add four `A` records on the apex** (`@` or blank host):

```
@   A   185.199.108.153
@   A   185.199.109.153
@   A   185.199.110.153
@   A   185.199.111.153
```

**Add one `CNAME` record for `www`**:

```
www   CNAME   <your-username>.github.io.
```

(The trailing dot matters on some providers. If yours rejects it, drop it.)

Delete any pre-existing `A` or `CNAME` records on `@` or `www` that point
somewhere else — leftover parking-page records will conflict.

### 4. Enable HTTPS

DNS propagation takes anywhere from 5 minutes to a few hours. Once GitHub
can verify the domain, the green checkmark appears next to "DNS check
successful" on the Pages page. Then the **Enforce HTTPS** checkbox becomes
active — **tick it**. Let's Encrypt provisions a cert automatically.

---

## Activate the inquiry form

The "Request Access" form posts to [FormSubmit](https://formsubmit.co)
at `hello@customlab.io`. Send one test submission — FormSubmit emails you
a one-time confirmation link. Click it and the form is live.

Until confirmed, submissions trigger FormSubmit's activation email
instead of reaching you.

---

## Updating the site

Edit `index.html`, then:

```bash
git add .
git commit -m "Update copy"
git push
```

Pages redeploys in ~30 seconds.

---

## File reference

| File | Purpose |
|---|---|
| `index.html` | Landing page |
| `404.html` | Not-found page |
| `CNAME` | Binds repo to `customlab.io` (keep exactly `customlab.io\n`) |
| `.nojekyll` | Disables Jekyll processing |
| `assets/logo.svg`, `eye.png`, `favicon.png` | Logo + favicons |
| `robots.txt`, `sitemap.xml` | SEO basics |

---

## Troubleshooting

**Pages shows 404 after enabling**: wait ~60s and hard-refresh. First deploy isn't instant.

**DNS check fails**: run `dig customlab.io +short` — you should see the four GitHub IPs. If not, DNS hasn't propagated yet. Also check you removed old parking-page records at the registrar.

**"Domain's DNS record could not be retrieved"**: GitHub sometimes caches failure. Wait 10 minutes and click "Check again".

**Site loads on `<user>.github.io/customlab-site` but not `customlab.io`**: the CNAME file is missing or not yet pushed. Confirm it's in the repo root and contains only `customlab.io` (no `http://`, no trailing spaces).

**HTTPS checkbox grayed out**: cert provisioning can take up to 24 hours after DNS verifies. Be patient.
