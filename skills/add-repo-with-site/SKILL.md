---
name: add-repo-with-site
description: Create a new website from nothing — interview the user about what the site must do, build and test it locally, review it, push it to a new GitHub repo, and put it live on GitHub Pages at <subdomain>.ryangano.com, optionally listing it on ryangano.com. Use when the user says "add a repo with a site", "start a new site", "make me a website for X", or runs /add-repo-with-site.
---

# Add a repo with a site

Takes an optional folder name and purpose: `/add-repo-with-site <folder-name> [what it's for]`.
The folder name is also the repo name. Ask for it if it's missing.

## Defaults

Every rule here holds unless the user says otherwise for this site:

1. **Repo**: `RyanGano/<folder-name>` on GitHub, in a new folder beside the user's other repos
   (the parent folder of the repo this session was started in). Ask if that's unclear.
2. **Hosting**: GitHub Pages, deployed by a GitHub Actions workflow on every push to `main`.
3. **Routing**: real paths only (`/items/42`), never `/#/`. See [`references/frontend.md`](references/frontend.md).
4. **Stack**: TypeScript + React (Vite) for the frontend. C# minimal API (.NET, latest LTS)
   for a backend, only if the site needs one.
5. **Address**: `<subdomain>.ryangano.com`. Always ask for the subdomain.
6. **ryangano.com**: always ask whether to list the site there.
7. **Theme**: light and dark mode, following the device setting.
8. **Update notice**: a page left open shows a Refresh button once a newer build is deployed.
   See [`references/frontend.md`](references/frontend.md), "Update notice".

## 1. Interview

Ask with AskUserQuestion: at most four questions per call, so this takes two or three rounds.
Offer the likely answers as options, with the default first. Skip anything the user already
answered in their request.

- **Purpose**: what the site is for and the one thing a visitor comes to do.
- **Audience**: family, friends, a club, the public? How technical are they?
- **Devices**: phone, desktop, or both. This sets which viewport gets designed first.
- **Traffic**: a handful of people, hundreds, or open to the internet.
- **Content and updates**: where the content comes from and how often it changes. Also who
  changes it: edits to the code, a file, or people using the site.
- **Data and backend**: does anything need saving between visits or sharing between people?
  If no, the site is static and stays that way.
- **Sign-in and security**: who can see what, and who can change what? Is any data private?
- **Performance**: slow connections, offline use, large media, or anything that needs to feel instant.
- **Source visibility**: the repo is public by default, since free GitHub Pages only serves
  public repos. A private repo means a second public repo holding only the built files
  ([`references/deploy.md`](references/deploy.md), "Private source").
- **Subdomain**: the `<subdomain>` in `<subdomain>.ryangano.com`.
- **ryangano.com**: list it on the home page for everybody, or keep it unlisted?

**Done when** every item above has an answer or an accepted default. Then show a brief: purpose,
audience, devices, the defaults kept, anything changed, and the planned pages or screens. Ask
"Build this?" and wait for a yes. This is the last time the build stops for the user before
DNS (step 5).

## 2. Build

Scaffold and build the site from the brief, following [`references/frontend.md`](references/frontend.md).
If there's a backend, also follow [`references/backend.md`](references/backend.md).

Write a `README.md` (what the site does, the live URL, how to run it) and a `CLAUDE.md` (stack,
layout, how it deploys, the brief's decisions and why). Put user-facing text in plain, short,
friendly US English. It should say what a visitor can do, never how the site was built.

Commit in small steps on `main` as you go, before the repo exists on GitHub.

## 3. Test locally

- `npm run lint`, `npm test` and `npm run build` pass. With a backend, `dotnet test` passes too.
- Add `.claude/launch.json` entries for the dev server and the production preview (`npm run
  preview`), then open the **preview** with `preview_start`. Check:
  - Every page renders, at the viewport the brief chose (`resize_window` preset `mobile` for phones).
  - Both color schemes (`resize_window` `colorScheme` `light` and `dark`), with readable contrast.
  - A deep link loads on a cold start, and Back/Forward work.
  - The main task from the brief can be completed start to finish.
  - The update notice: with the page open, overwrite `dist/version.json` with a different
    `build`, reload, dispatch `visibilitychange`, and the Refresh banner shows.
  - The console has no errors.

**Done when** every check above passed on the production build, with a screenshot of the main
screen in each theme.

## 4. Review

Run the `code-review` skill at `high` on the whole tree, then fix every real finding. Run `unslop`
on the README and on the site's visible text. Re-run step 3's commands after the fixes.

## 5. Publish

Follow [`references/deploy.md`](references/deploy.md): create the repo, push, turn on Pages,
set the custom domain, and have the user add the DNS record.

**Done when** `https://<subdomain>.ryangano.com/` and one deep link both load the live site
over HTTPS, checked in the browser.

## 6. List it on ryangano.com

Only if the user said yes. The home page is `RyanGano/home-page` (clone it beside the other
repos if it isn't there already). Use that repo's `add-portfolio-project` skill and follow its
`CLAUDE.md`. That covers the portrait screenshot, linking the repo only if it's public, lint
and format, and that a push to `main` deploys.

## 7. Report

Lead with the live URL, the repo URL, and whether it's on ryangano.com. Then list only the
decisions the user didn't make themselves and anything left for them to do.
