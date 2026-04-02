# Privacy Policy — Hosting Instructions

The `index.html` file in this directory is the complete privacy policy page for Simple CGPA.
Host it for free using one of the two options below.

---

## Option A — GitHub Pages (recommended, free)

1. Push this repo to GitHub (public or private).
2. Go to **Settings → Pages** in your GitHub repository.
3. Set **Source** to `Deploy from a branch`, choose `main` and folder `/ (root)`.
4. GitHub will give you a URL like `https://<username>.github.io/<repo>/privacy_policy/`.

That URL is your privacy policy link for the Play Console.

---

## Option B — Google Sites (no code, free)

1. Go to [sites.google.com](https://sites.google.com) and create a new site called **Simple CGPA Privacy**.
2. Insert an **Embed** block and paste the contents of `index.html`.
3. Publish the site — Google gives you a free `https://sites.google.com/view/...` URL.

---

## Option C — Your own server and domain (recommended if you already have hosting)

If you own a domain (for example **agasoftsystem.com**) and a web server, host the contents of this folder so `index.html` is served over **HTTPS**.

### Which subdomain to use

Use a **dedicated subdomain** so the policy URL is stable and easy to remember. Common choices:

| Subdomain | Example URL | Notes |
|-----------|-------------|--------|
| **privacy** (recommended) | `https://privacy.agasoftsystem.com/` | Clear for users and Play reviewers; one small site or single page. |
| **legal** | `https://legal.agasoftsystem.com/` | Good if you add terms of service later. |
| **www** (path instead) | `https://www.agasoftsystem.com/privacy/simple-cgpa/` | Use a **path** on the main site if you prefer not to add DNS records. |

**Recommended for this app:** `https://privacy.agasoftsystem.com/`  
Point DNS **A/AAAA** or **CNAME** for `privacy` to your server, upload `index.html` (and any assets) to the document root for that vhost, and ensure TLS (HTTPS) is enabled.

### What to paste in Play Console

Use the full HTTPS URL where the policy loads in a browser, for example:

`https://privacy.agasoftsystem.com/`

(Trailing slash is optional; both are usually fine.)

---

## Privacy policy URL format expected by Play Console

Any public **HTTPS** URL that loads your policy without login, for example:

- `https://privacy.agasoftsystem.com/`
- `https://your-domain.com/privacy_policy/`
- `https://<username>.github.io/<repo>/privacy_policy/`

Paste that URL in **Play Console → Store presence → Main store listing** (Privacy policy) and under **Policy** sections as requested.
