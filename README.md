# Liahna Rebello · Portfolio

A personal portfolio built with Astrofy, featuring a home page and resume for a University of Maryland student studying Information Systems and Supply Chain Management with a Spanish minor.

## Run locally

Install dependencies with pnpm 8, then start the Astro development server:

```sh
pnpm install --frozen-lockfile
pnpm dev
```

## GitHub Pages

The workflow in `.github/workflows/deploy.yml` builds and deploys the static site when changes are pushed to `main`. In the repository’s **Settings → Pages**, choose **GitHub Actions** as the publishing source.

The Astro config reads `GITHUB_REPOSITORY` during deployment to set the GitHub Pages site URL and repository base path. For a project site, this produces a URL under `/<repository>/`; for a `username.github.io` repository, it uses the domain root.

## Personalize the draft

The initials badge is temporary. Contact links currently point to the email, LinkedIn, and GitHub profiles provided for this draft.
