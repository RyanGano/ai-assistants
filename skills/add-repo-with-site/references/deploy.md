# Deploy to GitHub Pages at <subdomain>.ryangano.com

`ryangano.com` is a verified Pages domain on the account, so its subdomains can't be claimed by
anyone else. DNS is at Porkbun, and the user manages it.

## Workflows

`.github/workflows/deploy.yml` runs on push to `main`, on pull requests into `main`, and on
`workflow_dispatch`:

- `build` job: checkout, `setup-node` (current LTS, npm cache), `npm ci`, `npm run lint`,
  `npm test`, `npm run build`. On anything but a pull request, `actions/upload-pages-artifact`
  with `dist`.
- `deploy` job, only on `main` pushes and dispatches: `needs: build`, environment
  `github-pages`, `actions/deploy-pages`. Permissions are `pages: write` and `id-token: write`,
  with `contents: read` at the top.
- `concurrency: { group: pages, cancel-in-progress: false }` for deploys. Pull requests get
  their own group.
- Use the latest major version of each action.

`.github/dependabot.yml`: npm (plus nuget for a backend) and github-actions, weekly, with
minor-and-patch and major grouped separately. Pull requests only run the checks, so Dependabot
updates can be merged once green.

## Create and push

```
gh repo create RyanGano/<repo> --public --source . --push --description "<one line from the brief>"
```

Then turn on Pages from Actions and set the domain:

```
gh api -X POST repos/RyanGano/<repo>/pages -f build_type=workflow
gh api -X PUT  repos/RyanGano/<repo>/pages -f cname=<subdomain>.ryangano.com
```

The `CNAME` file in `public/` documents the domain, but an Actions deploy takes the domain from
this API setting.

## DNS

Ask the user to add a record at Porkbun, unless they say it already exists:
type `CNAME`, host `<subdomain>`, answer `ryangano.github.io`. Check it with
`nslookup <subdomain>.ryangano.com` (Resolve-DnsName works too) until it resolves to GitHub's
addresses.

Once `gh api repos/RyanGano/<repo>/pages` shows the certificate approved, turn on HTTPS:

```
gh api -X PUT repos/RyanGano/<repo>/pages -F https_enforced=true
```

Certificates can take a while. Re-check every few minutes with a background wait, not a tight loop.

## Watch and verify

Watch the deploy run to the end (`gh run watch <id> --exit-status`). Then open
`https://<subdomain>.ryangano.com/` and one deep link in the browser, and check that both render
and the console is clean.

## Private source

When the user wants the source private: create `RyanGano/<repo>` as `--private`, and create
`RyanGano/<repo>-public` as an empty public repo with Pages serving its `main` branch root
(`build_type=legacy`, `source[branch]=main`, `source[path]=/`, and the same `cname`).

The private repo's workflow builds, then pushes `dist` to the public repo as a single orphan
commit, with `CNAME` and `.nojekyll` added. Without the `CNAME`, Pages drops the domain. The
push authenticates with an SSH deploy key that has write access on the public repo, stored as
the private repo's `SITE_DEPLOY_KEY` secret, with GitHub's published host key pinned in
`known_hosts`. Skip the publish step when `github.actor` is `dependabot[bot]`. Generating and
installing the key pair is the user's step. Give them the exact `ssh-keygen`,
`gh repo deploy-key add` and `gh secret set` commands, then delete the local key files.
