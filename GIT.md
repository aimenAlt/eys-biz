# EYS Git and GitHub

Master playbook for version control across the Elevate Your Space Handyman workspace.

Run git from the **project directory**, not this workspace root, unless you are editing hub files (`README.md`, this document, `.cursor/rules`).

## Workspace vs repos

`/Users/aimen/biz/EYS-Biz` is a local Cursor workspace. It is **not** a monorepo and does **not** use git submodules.

| What | GitHub | Role |
| --- | --- | --- |
| This hub | [aimenAlt/eys-biz](https://github.com/aimenAlt/eys-biz) | Workspace docs only |
| `eys/` | [aimenAlt/eys](https://github.com/aimenAlt/eys) | Marketing site |
| `eys-brochure/` | [aimenAlt/eys-brochure](https://github.com/aimenAlt/eys-brochure) | Print brochure + letter ad |
| `eys-photo-curator/` | [aimenAlt/eys-photo-curator](https://github.com/aimenAlt/eys-photo-curator) | Photo curation CLI |
| `eys-social-studio/` | [aimenAlt/eys-social-studio](https://github.com/aimenAlt/eys-social-studio) | Desktop media studio |
| `eys-project-starter-pack/` | [aimenAlt/eys-project-starter-pack](https://github.com/aimenAlt/eys-project-starter-pack) | Website starter docs |
| `seo-implementation-roadmap/` | [aimenAlt/seo-implementation-roadmap](https://github.com/aimenAlt/seo-implementation-roadmap) | SEO specs |

Owner: personal GitHub account **aimenAlt**. Default branch: **main**. Remote: `https://github.com/aimenAlt/<name>.git`.

## Agent rules

- Commit or push only when the user asks (this initial publish was an exception).
- Never update git config (`user.name`, `user.email`, remotes beyond `origin`, etc.).
- Never force-push `main`. Never `--no-verify` / skip hooks unless the user asks.
- Never `git add` secrets, `node_modules`, Rust `target/`, press PDFs, e2e videos, SQLite libraries, or job photo dumps.
- Review `git status` before every commit. Do not blindly `git add .`.
- Do not rewrite [aimenAlt/eys](https://github.com/aimenAlt/eys). It is already live.

GitHub rejects files over **100 MB**. Keep generated artifacts out of git.

## Public vs private

Repos are **public for now**. Flip a single repo to private in GitHub Settings if it starts holding something that should not be world-readable. Do not convert the whole set unless asked.

GitHub Free already includes private repos. You do **not** lose Issues, PRs, Projects, Actions, Secrets, Environments, or Cloudflare deploys by going private.

What private costs on a Free personal account:

- **Actions minutes:** public = unlimited; private = 2,000 min/month. The `eys` Cloudflare workflow would count against that quota if that repo were private.
- **GitHub Pages:** private Pages needs GitHub Pro. `eys` has a legacy Pages workflow.
- **Visibility:** source is not world-readable (that is the point).

What staying public means here:

- `seo-implementation-roadmap` is a competitive SEO plan.
- `eys-social-studio` is unpublished product architecture.
- Photo-curator examples include real job slugs (not client photos).

Even public repos must never contain `.env`, `.dev.vars`, tokens, client originals, or printer `output/` trees.

## Never commit

- `.env`, `.env.*` (keep `.env.example`), `.dev.vars`
- `node_modules/`, `dist/`, `.astro/`, Rust `target/`
- `eys-brochure/output/` (press/proof PDFs)
- Social Studio `test-artifacts/`, `tmp-e2e-library/`, `~/EYS-Social-Studio/`, `*.sqlite`
- Job photo dumps (`Downloads`, `EYS-PHOTO-CURATION/`)
- `.DS_Store`, `.idea/`

## Per project

### eys — marketing site

- **Repo:** [aimenAlt/eys](https://github.com/aimenAlt/eys) (already exists).
- **Use:** Astro site for eyshandyman.com. `main` is production.
- **Deploy:** push to `main` runs [`.github/workflows/deploy-cloudflare.yml`](eys/.github/workflows/deploy-cloudflare.yml) (Cloudflare Pages). Production also via Actions → Run workflow. Do not also connect Cloudflare “Connect to Git” (double deploy).
- **Track:** source, content collections, approved `public/` images, workflows.
- **Ignore:** `dist/`, `node_modules/`, `.env`, `.astro/`, `.idea/`, `.screenshots/`.

### eys-brochure — print production

- **Repo:** [aimenAlt/eys-brochure](https://github.com/aimenAlt/eys-brochure).
- **Use:** Vite preview + Playwright export of brochure and letter ads. No hosting.
- **Track:** `src/`, `public/`, scripts, HTML entrypoints.
- **Ignore:** `output/` (regenerate with `npm run export` / `export:ad`), `dist/`, `node_modules/`, `.idea/`.
- Printer handoff PDFs stay on disk; they are not the source of truth.

### eys-photo-curator — agent toolkit

- **Repo:** [aimenAlt/eys-photo-curator](https://github.com/aimenAlt/eys-photo-curator).
- **Use:** Cursor agent runs `./bin/eys-curate` against photo folders **outside** this repo.
- **Track:** Python app, prompts, example YAML/JSON.
- **Never track:** original job photos or curation output trees.

### eys-social-studio — desktop app

- **Repo:** [aimenAlt/eys-social-studio](https://github.com/aimenAlt/eys-social-studio).
- **Use:** Tauri app + optional Cloudflare Worker. Library lives in `~/EYS-Social-Studio/` (gitignored).
- **Track:** apps, packages, cloud source, docs, sanitized fixtures.
- **Ignore:** `target/`, `node_modules/`, `.dev.vars`, `.wrangler/`, `test-artifacts/`, `tmp-e2e-library/`, SQLite, recordings.
- **CI:** `.github/workflows/ci.yml` in this repo (not the hub). Pushing workflow files requires a GitHub token with the `workflow` scope (`gh auth refresh -s workflow`).

### eys-project-starter-pack — website docs

- **Repo:** [aimenAlt/eys-project-starter-pack](https://github.com/aimenAlt/eys-project-starter-pack).
- **Use:** Bootstrap docs and Cursor rules for the site. Live site work happens in `eys`.
- **Track:** markdown + `.cursor/rules`. Ignore `.DS_Store`.

### seo-implementation-roadmap — SEO specs

- **Repo:** [aimenAlt/seo-implementation-roadmap](https://github.com/aimenAlt/seo-implementation-roadmap).
- **Use:** Sequenced SEO plans and status. Code changes land in `eys`.
- **Track:** markdown only.

### eys-biz — this hub

- **Repo:** [aimenAlt/eys-biz](https://github.com/aimenAlt/eys-biz).
- **Track:** `README.md`, `GIT.md`, `.cursor/rules/`, `.gitignore`.
- Sibling project folders are gitignored here even though they sit next to these files on disk.

## Clone onto a new machine

```bash
mkdir -p ~/biz
git clone https://github.com/aimenAlt/eys-biz.git ~/biz/EYS-Biz
cd ~/biz/EYS-Biz
git clone https://github.com/aimenAlt/eys.git
git clone https://github.com/aimenAlt/eys-brochure.git
git clone https://github.com/aimenAlt/eys-photo-curator.git
git clone https://github.com/aimenAlt/eys-social-studio.git
git clone https://github.com/aimenAlt/eys-project-starter-pack.git
git clone https://github.com/aimenAlt/seo-implementation-roadmap.git
```

Job photos stay outside git (for example `~/Downloads/EYS Stuff/photos`).
