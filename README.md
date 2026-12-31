# App support pages

Static support and privacy pages for the apps listed on this site.

Hosted on **Vercel** (no Node, no build step).

## Local preview

Open `index.html` in a browser, or:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy on Vercel (free `*.vercel.app` domain)

1. Commit and push this repo to GitHub (`main`).
2. Sign in at [vercel.com](https://vercel.com) with GitHub (Hobby plan).
3. **Add New → Project** → import `Evanl01/enscribe-app-pages`.
4. Settings on the import screen:
   - Framework Preset: **Other**
   - Root Directory: `/`
   - Build Command: empty
   - Output Directory: empty
5. Set **Project Name** to whatever you want in the URL. That becomes:
   `https://<project-name>.vercel.app`
6. Deploy. Later pushes to `main` republish automatically.

### App Store URLs (after deploy)

Replace `<project-name>` with the Vercel project name:

- Support (Crossword Traveller): `https://<project-name>.vercel.app/crossword-traveller`
- Support (Maven Reader): `https://<project-name>.vercel.app/maven-reader`
- Privacy: `https://<project-name>.vercel.app/privacy`

## Leave GitHub Pages / `dev.enscribe.online`

1. GitHub repo → **Settings → Pages** → unpublish / set source to **None**.
2. Cloudflare DNS → delete the `dev` CNAME that pointed at `evanl01.github.io`.

You do not need a custom domain on Vercel if you are using `*.vercel.app`.

## Add another app

Create a folder with a support page:

```
other-app/
  index.html      # support (how to use / contact)
```

Link it from the root `index.html`. Point store privacy URLs at the shared `/privacy`.
