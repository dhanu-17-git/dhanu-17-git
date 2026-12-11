# 🏴‍☠️ The Will of D. · Grand Line Edition GitHub Profile — Customization & Deployment Guide

Everything in this folder (`dhanu-17-git/`) is pre-configured for **`dhanu-17-git`** (**DHANUSH M**, **STUDENT @ NIE**). Follow the steps below to publish it as your special GitHub Profile README and activate the automated contribution graphs.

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

> **Note:** Make sure `.github/workflows/profile-3d.yml`, `.github/workflows/github-snake.yml`, all 5 `.svg` banners (`hero.svg`, `pirate-code.svg`, `haki-arsenal.svg`, `bounty-id.svg`, `grand-line-connect.svg`), and `README.md` are included in the commit. (You can keep or ignore `8k-masters/` depending on whether you want the 8K PNG wall art archived in the repo.)

---

## 2. Enable GitHub Actions for the 3D Log Pose & Contribution Snake

Two workflows live inside `.github/workflows/`:

| Workflow | Output | Schedule |
| :--- | :--- | :--- |
| `.github/workflows/profile-3d.yml` | `./profile-3d-contrib/profile-night-view.svg` on `main` | Daily `18:00 UTC` + push to `main` + manual |
| `.github/workflows/github-snake.yml` | `github-contribution-grid-snake-dark.svg` & `github-contribution-grid-snake-crimson.svg` on `output` branch | Daily `00:00 UTC` + push to `main` + manual |

### One-time GitHub Permissions Setup
1. Open `https://github.com/dhanu-17-git/dhanu-17-git/settings/actions`.
2. Under **Workflow permissions**, select **Read and write permissions** and click **Save**.
3. Go to the **Actions** tab:
   - Click **3D Grand Line Log Pose ⚓** → **Run workflow** (`main`) to generate `./profile-3d-contrib/profile-night-view.svg` immediately.
   - Click **Generate Grand Line Snake 🐍** → **Run workflow** (`main`) to create the `output` branch and render `github-contribution-grid-snake-dark.svg`.
4. Pull locally (`git pull origin main`) once the 3D action commits `./profile-3d-contrib/`.

> **Tip:** Both workflows are already pinned to `dhanu-17-git`. If you ever want the crimson/gold Grand Line snake (`github-contribution-grid-snake-crimson.svg`) instead of the dark palette, swap `github-contribution-grid-snake-dark.svg` in `README.md` for `github-contribution-grid-snake-crimson.svg`.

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
