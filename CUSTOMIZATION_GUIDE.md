# 🏴‍☠️ The Will of D. · Grand Line Edition GitHub Profile — Customization & Deployment Guide

Everything in this folder (`dhanu-17-git/`) is pre-configured for **`dhanu-17-git`** (**DHANUSH M**, **STUDENT @ NIE**). Follow the steps below to publish it as your special GitHub Profile README and customize your contact links.

---

## 1. Deploy to `github.com/dhanu-17-git/dhanu-17-git`

GitHub displays the `README.md` from a special repository that matches your exact username (`dhanu-17-git/dhanu-17-git`).

1. On GitHub, create a **public** repository named **`dhanu-17-git`** (if it does not exist yet).
   - Keep the default branch named **`main`**.
2. From inside this folder (`dhanu-17-git/`), initialize and push everything to `main`:

```bash
git init
git branch -M main
git remote add origin https://github.com/dhanu-17-git/dhanu-17-git.git
git add .
git commit -m "feat: launch The Will of D. Grand Line GitHub profile"
git push -u origin main
```

> **Note:** Make sure `README.md` and all SVG assets (`hero.svg`, `divider-slash.svg`, `grand-line-reel.svg`, `haki-arsenal.svg`, `bounty-id.svg`, `mission-agrimart.svg`, `mission-ksp.svg`, `mission-agentic.svg`, `mission-academic.svg`, `grand-line-connect.svg`) are included in the commit. (You can keep or `.gitignore` `8k-masters/` depending on whether you want the 8K PNG wall art archived in the repo.)

---

## 2. Optional: Re-enabling 3D Contribution & Snake Actions (SHA-1 Repos Only)

Automated `.github/workflows/*.yml` files (`profile-3d.yml` and `github-snake.yml`) are **intentionally omitted** here because third-party actions such as `yoshi389111/github-profile-3d-contrib` and `Platane/snk` can fail on repositories created with **SHA-256** object format, producing red failed Action runs on every push.

If your `dhanu-17-git/dhanu-17-git` repository uses standard **SHA-1** and you want automated graphs:

1. Open `https://github.com/dhanu-17-git/dhanu-17-git/settings/actions` and set **Workflow permissions** to **Read and write permissions**.
2. Add `.github/workflows/profile-3d.yml` (using `yoshi389111/github-profile-3d-contrib@latest` with `USERNAME: dhanu-17-git`) and/or `.github/workflows/github-snake.yml` (using `Platane/snk/svg-only@v3` with `github_user_name: dhanu-17-git` pushing to an `output` branch).
3. Run the workflows once from the **Actions** tab, then embed `./profile-3d-contrib/profile-night-view.svg` or `https://raw.githubusercontent.com/dhanu-17-git/dhanu-17-git/output/github-contribution-grid-snake-dark.svg` in `README.md`.

---

## 3. Swap Placeholder Social Links

Two files contain placeholder social handles ready for your real contact URLs:

### A. `README.md` — `SAILING CREW` badges
Open `README.md` near the bottom under `#### ⚓ SAILING CREW` and replace the three placeholder `href` targets:
- LinkedIn: replace `https://www.linkedin.com/in/your-linkedin-handle`
- X / Portfolio: replace `https://x.com/your-handle`
- Email: replace `mailto:your-email@example.com`

*(The GitHub badge and Komarev visitor counter are already wired to `dhanu-17-git` with the `#e11d48` crimson theme.)*

### B. `grand-line-connect.svg` — Den Den Mushi visual card
Open `grand-line-connect.svg` and search for the placeholder labels in the 2×2 card grid:
- `[add handle]` → your LinkedIn handle (e.g., `in/dhanush-m`)
- `[add link]` → your Portfolio domain or X handle (e.g., `@dhanu_17`)
- `[add email]` → your email address

> **Cache busting:** When you update any `.svg` file and push to GitHub, increment `?v=1` → `?v=2` in `README.md` (e.g., `./grand-line-connect.svg?v=2`) so GitHub's Camo image proxy refreshes immediately.
