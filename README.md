# MigraineScan Web

Static web pages for the MigraineScan iOS app.

## Pages

- `/` — App landing page with links to support and privacy policy
- `/support.html` — Support page (required by App Store Connect)
- `/privacy.html` — Privacy Policy (required by App Store Connect)

## Hosting

These pages are hosted via **GitHub Pages**.

### Setup

1. Push this repo to GitHub
2. Go to repo **Settings → Pages**
3. Set Source to **Deploy from a branch** → branch `main`, folder `/ (root)`
4. GitHub will publish to `https://<your-username>.github.io/migrainescan-web/`
   (or a custom domain if configured)

## App Store Connect URLs

Once live, enter these URLs in App Store Connect:

| Field | URL |
|---|---|
| **Support URL** (App Information) | `https://<your-domain>/support.html` |
| **Privacy Policy URL** (App Privacy) | `https://<your-domain>/privacy.html` |

## Custom Domain (optional)

To use `migrainescan.app`:
1. Add a `CNAME` file to this repo containing your domain
2. Configure your DNS with a CNAME pointing to `<your-username>.github.io`
