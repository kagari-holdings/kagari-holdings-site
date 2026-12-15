# Website Collaboration

Repository: https://github.com/kagari-holdings/kagari-holdings-site

## Propose a change

1. Start from the latest `main` and create a separate branch such as `codex/topic`, `claude/topic` or `feature/topic`.
2. Make only the requested changes. Follow the development and preservation rules in [README.md](README.md).
3. Run the site, font and build checks listed in the README.
4. Push the branch and open a pull request against `main`.
5. Check the Vercel preview, including desktop and mobile layouts. Add its URL and the verification results to the pull request.
6. Request review from @Tomo-Kgr. Production is updated only after approval and merge into `main`.

## Production controls

`main` is the production branch. Changes from contributors require code-owner approval, passing `Site checks` and a successful Vercel preview. New commits invalidate earlier approvals. Only @Tomo-Kgr may update `main`; force pushes and branch deletion are disabled.

The owner may publish their own approved changes without a separate reviewer, but required checks still apply. Contributors and AI assistants must not bypass review, change these controls, or deploy directly to production. Publication still requires explicit user approval.

Claude and other editing tools must work on a branch and open a pull request. Repository access does not grant permission to publish, change DNS, add billing, modify account permissions, or share internal documents.

## Connected services

The organization's Claude GitHub MCP Connector has access to this repository. In Claude, select `kagari-holdings/kagari-holdings-site` and read this guide and the README before proposing a change.

The Vercel GitHub App connects this repository to the existing `kagari-holdings-site` project. Branch updates create previews; approved changes merged into `main` update `https://kagariholdings.com/`. Do not create a replacement project or change domain settings when proposing website edits.

## Credentials and source material

Never commit API keys, `.env` files, private company documents, Teams exports, review reports or unpublished drafts. This repository is public. Keep internal source material in the company's approved private storage.

Vercel previews must remain non-indexable. Do not disable preview authentication or change the production domain to make review easier.

## Existing local clones

Update the old personal-repository remote without making a new repository:

```sh
git remote set-url origin https://github.com/kagari-holdings/kagari-holdings-site.git
git fetch origin
```
