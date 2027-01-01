# Abdulhameed & Habiba — Engagement Party Planner

A single-file, interactive planner for designing an engagement party:
colours (with a Colour Studio), flowers with an Egypt local/imported/season
guide, famous mixes and a mix studio, an optional finishing-touches
Shortlist, a party-day Helpers view, and a printable plan.
Everything runs locally in the browser — choices save automatically
(localStorage) and can be shared with a generated link.

## Deploy on GitHub Pages (easiest — website upload)

1. On GitHub, create a new repository named `engagement-planner`
   (public, so the free Pages plan works; add no README — start empty).
2. In the new repo, choose **Add file → Upload files**, then drag in
   `index.html` from this package, and commit directly to `main`.
3. Open the repo **Settings → Pages**.
4. Under *Build and deployment*, set Source = **Deploy from a branch**,
   Branch = **main** / **/ (root)**, then Save.
5. Wait 1–2 minutes, then visit:
   `https://YOUR-USERNAME.github.io/engagement-planner/`

## Or deploy with git (terminal)

```bash
git init
git add index.html .nojekyll README.md
git commit -m "Engagement party planner"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/engagement-planner.git
git push -u origin main
```

Then enable Pages as in steps 3–5 above.

## Updating the site later

Rebuild `index.html` from the source project, then either re-upload it
in the GitHub website (replace the existing file) or:

```bash
git add index.html && git commit -m "Update planner" && git push
```

GitHub Pages refreshes within a minute or two.

## Privacy note

GitHub Pages links are public to anyone who has the URL (the repository
code is visible too on a public repo). The planner itself stores choices
only in each visitor's browser — opening the link starts from the
built-in defaults unless a shared `#plan=` link is used.
