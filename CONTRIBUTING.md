# Website Collaboration

Repository: https://github.com/kagari-holdings/kagari-holdings-site

## Propose a change

1. Start from the latest `main` and create a separate branch such as `codex/topic`, `claude/topic` or `feature/topic`.
2. Make only the requested changes. Follow the development and preservation rules in [README.md](README.md).
3. Run the site, font and build checks listed in the README.
4. Push the branch and open a pull request against `main`.
5. Check the Vercel preview, including desktop and mobile layouts. Add its URL and the verification results to the pull request.
6. The person responsible for the change reviews the latest preview and explicitly approves publication. They may merge their own pull request once both required checks pass. Another maintainer's approval is not required.

## Production controls

`main` is the production branch. A pull request, passing `Site checks` and a successful `Vercel` build are required. The branch must be up to date and review conversations must be resolved. Another person's review and code-owner approval are not required.

Repository collaborators with Write access may merge their own pull requests. The designated collaborators are `Tomo-Kgr`, `YutaroOhkawa` and `EijiNagakura`; invitations must be accepted before access is active. No repository Admin or Vercel billing access is needed for this workflow. Direct pushes to `main`, force pushes and branch deletion remain prohibited, including for administrators.

Claude and other editing tools must work on a branch and open a pull request. Stop after creating the preview until the person requesting the change explicitly approves publication. After approval, the assistant may merge the specified pull request only when its latest checks pass, then verify the automatic production deployment. Do not merge while checks are pending or failing, bypass protections, or deploy directly with a production command.

Repository access does not grant permission to change DNS, billing, account permissions or preview authentication, or to share internal documents.

## Open a preview and publish

1. Open the pull request URL returned by Claude. Find the Vercel bot's table, wait for **Ready**, then select **Preview** in its Actions column. Select the Preview link, not the project name or Ready link, which lead to the Vercel dashboard. The direct `vercel.app` preview URL returned by Claude opens the same site. The `kagariholdings.com` domain still shows production, not unmerged changes.
2. Wait for the Vercel deployment to finish, then review the changed pages on desktop and mobile. After requesting further edits on the same branch, wait for its new deployment and open the latest preview; a commit-specific URL does not update itself.
3. The owner approved anonymous preview access on 2026-12-15; viewing the preview site requires no Vercel account. If a dashboard asks you to log in, return to the PR and open **Preview** or the direct `vercel.app` URL. If that exact preview URL still requests access, report it rather than changing account settings or buying a plan.
4. When satisfied, tell Claude to publish the specific pull request, or use **Squash and merge** / **Merge pull request**, then **Confirm** on GitHub. Both `Site checks` and `Vercel` must be successful. If GitHub requires the branch to be updated, update it and rerun the checks first.
5. Wait for the production deployment to succeed, then open `https://kagariholdings.com/` and verify the changed pages. A merged PR alone does not prove deployment success. If deployment fails, do not claim publication succeeded or bypass the checks.

## Connected services

The organization's Claude GitHub MCP Connector has access to this repository. In Claude, select `kagari-holdings/kagari-holdings-site` and read this guide and the README before proposing a change.

The Vercel GitHub App connects this repository to the existing `kagari-holdings-site` project. Branch updates create previews; approved changes merged into `main` update `https://kagariholdings.com/`. Do not create a replacement project or change domain settings when proposing website edits.

## Credentials and source material

Never commit API keys, `.env` files, private company documents, Teams exports, review reports or unpublished drafts. This repository is public. Keep internal source material in the company's approved private storage.

Vercel previews must retain `noindex, nofollow` metadata and a disallow-all robots file. Preview authentication is disabled for this project by explicit owner approval; existing and future preview URLs can be viewed by anyone who obtains them. Search exclusion is not an access-control mechanism. Do not put confidential material in previews or change this access policy or the production domain without approval.

## Existing local clones

Update the old personal-repository remote without making a new repository:

```sh
git remote set-url origin https://github.com/kagari-holdings/kagari-holdings-site.git
git fetch origin
```
