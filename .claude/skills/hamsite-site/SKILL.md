---
name: hamsite-site
description: Create, update or remove a site on hamsite.dev (free hosting for amateur radio projects) and open the pull request for it, or set up publishing to it automatically from the user's own repository. Use whenever someone wants a site at <name>.hamsite.dev, wants to add or change pages on their site, build a project/club/station page for it, remove it, publish it from GitHub Pages, a build or GitHub Actions, or asks how to submit, why their hamsite PR check failed, about a code email, or what to do next. Covers choosing a free name, hamsite.json, the file rules, self-checking, forking and opening the PR with gh, the GitHub sign-in and QRZ email code confirmation, reading the bot's comment, the ready-made publishing workflow, limits, ownership and removal.
---

# Submitting a hamsite.dev site

hamsite.dev is free static hosting for amateur radio projects at `<name>.hamsite.dev`, for
licensed radio amateurs. Sites are usually about a project (software, hardware, antennas, a
club, a net), not a callsign: the name can be anything free. The callsign is only there to
prove the person is licensed.

Each site is one folder, `sites/<name>/`, in the `hamsite-dev/hamsite` repository. A pull
request adds or changes it. A bot checks the PR and comments a Confirm link: the person signs
in with GitHub there, and enters a 6-digit code emailed to the address on their callsign's
QRZ.com page. Then the bot merges it, and the site is live about a minute later.

**Only ever change files inside the user's own `sites/<name>/` folder.** A PR from someone who
isn't a maintainer that touches anything else (.github/, README, template/, another site)
fails automatically. One site per PR.

The code that checks and serves sites is private: you can't run the checks locally. Instead,
check the site against the rules below before opening the PR. The bot then runs the real checks
on the PR and comments exactly what to fix.

## 1. Gather what's needed

Ask the user for anything you don't know:

- **Name** for the subdomain: usually the project's name (e.g. `tiny-sdr`). Anything free works.
- **Callsign**, e.g. `M0ABC`: capitals, no `/P`, `/M` or prefixes. It must be on QRZ.com **with
  an email address they can read**, or the confirmation code can't be sent. A callsign can only be
  used by one GitHub account: if it's already on another account's site, the PR is refused
  (moved accounts: email abuse@hamsite.dev).
- **GitHub username**: run `gh api user --jq .login` if `gh` is logged in, and confirm it with them.
  If `gh` isn't installed or logged in, help them with `gh auth login`, or use the browser route
  below.
- **One line** describing the project: required, 10 to 200 characters. It says what the site is
  and is shown in the searchable index at https://hamsite.dev/sites, so make it specific
  ("A pocket-sized SDR for 2m and 70cm", not "My site").

## 2. Check the name is free

A name is free when all of these hold:
- it matches `^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?$`: lowercase letters, digits and hyphens,
  1 to 63 characters, not starting or ending with a hyphen. One level only (`tiny-sdr`, not
  `a.b`),
- it doesn't have `--` as its 3rd and 4th characters (so no `xn--`),
- it isn't taken or reserved: fetch `https://hamsite.dev/_hamsite/sites.json` (e.g.
  `curl -s https://hamsite.dev/_hamsite/sites.json`) and check it's in neither its `sites` nor
  its `reserved` list,
- there is no `sites/<name>/` folder on main either (`git pull`, then `ls sites/`): a site merged
  in the last minute may not be in the list yet.

To browse existing sites, see https://hamsite.dev/sites.

## 3. Create the site

The only required file is `sites/<name>/hamsite.json`, with exactly these three fields:

```json
{
  "owner": "their-github-username",
  "callsign": "M0ABC",
  "description": "A pocket-sized SDR for 2m and 70cm"
}
```

No other fields are allowed. `owner` must be the GitHub account that opens the PR (a valid
GitHub username: letters, digits and single hyphens, up to 39 characters). Once a site exists, its
owner is fixed (checked by GitHub account id, so a renamed account still works): `owner` can't be
changed in a PR. To give a site to someone else, email abuse@hamsite.dev or open an issue. `callsign` is in
capitals, 3 to 10 letters and digits with at least one of each, without `/P`, `/M` or prefixes.
`description` is required, 10 to 200 characters. Without an `index.html` the site gets an
automatic page with the callsign. To give them a real site, add `index.html` and other files.
`template/index.html` is a starting point. Build what they ask for: station details, QSL info,
projects, logs and so on.

Rules (the PR check fails if any are broken):
- Static files only. Allowed extensions (case doesn't matter): html htm css js mjs map json xml
  txt md webmanifest png jpg jpeg gif webp avif svg ico bmp woff woff2 ttf otf pdf mp3 ogg oga
  wav flac mp4 webm adi adif cbr csv tsv kml kmz gpx geojson. Files with no extension aren't
  allowed.
- File and folder names: letters, digits, `.`, `_` and `-`, up to 128 characters, not starting
  with `.` or `-`. No symlinks or submodules.
- Usually at most 5 MB a file, 25 MB and 1,000 files a site, 10 sites per GitHub user, and a
  10 to 200 character description. Also at most 3 new sites a day per user, and 6 updates an hour
  (30 a day) to one site: past that, the PR waits and the bot says when to comment `/recheck`.
  Brand-new GitHub accounts (under a week old) wait for a maintainer to look before any code is
  sent. The current values are in the `limits` of
  `https://hamsite.dev/_hamsite/sites.json`; the team can raise them for a user or site on request
  (ask in the PR).
- Use relative links (`about.html`, `img/rig.jpg`). The site is served at the root of its own
  subdomain, so `/about.html` works too. `404.html` in the folder becomes its "not found" page.
- **Avoid `<form>`, password fields, `<meta http-equiv="refresh">` and JavaScript redirects to other
  sites.** They aren't forbidden, but they stop the automatic merge until a maintainer has looked.
  Tell the user if their site needs any of them.
- Follow `TERMS.md`: legal, about them or radio, non-commercial, no impersonation.

## 4. Check it yourself

There is no local checker. Before opening the PR, go through it by hand:
- `hamsite.json` is valid JSON with exactly `owner`, `callsign` and `description`, as above.
- The name passes step 2.
- Every file has an allowed extension and a valid name, and the sizes are within the limits
  (`find sites/<name> -type f | wc -l` and `du -sh sites/<name>` help).
- The PR changes nothing outside `sites/<name>/`.

To preview, open `sites/<name>/index.html` in a browser (or run `python3 -m http.server` inside
the folder, so root-relative links like `/about.html` work). After the PR is opened, the bot's
comment is the final word; comment `/recheck` to run the checks again.

## 5. Open the pull request

With `gh` (from the repository root):

```bash
gh repo fork --remote --remote-name fork   # once; skip if their fork remote exists
git checkout -b site/<name> origin/main
git add sites/<name>
git commit -m "Add <name>.hamsite.dev"      # or "Update <name>.hamsite.dev"
git push -u fork site/<name>
gh pr create --repo hamsite-dev/hamsite --head <github-username>:site/<name> \
  --title "Add <name>.hamsite.dev" \
  --body "- [x] I hold the callsign in hamsite.json, and I've read the terms."
```

Show the user the PR link. If the user has push access to hamsite-dev/hamsite (a maintainer),
push a branch there instead of forking.

**Browser route** (no git or gh): fill in the form at https://hamsite.dev, or on GitHub open
`https://github.com/hamsite-dev/hamsite/new/main?filename=sites/<name>/hamsite.json`, paste the
JSON, and click Commit changes → Create pull request. To add files later: open their folder on
GitHub → Add file → Upload files.

## 6. After opening it

Tell the user plainly:
- **For a new site, or a changed callsign:** the bot comments a **Confirm** link on the PR. Open
  it, sign in with GitHub (the same account that opened the PR), pass the quick human check, press
  **Email me the code**, and enter the 6-digit code emailed to the address on their QRZ.com page
  (check spam too). Nothing is emailed until they press the button. The email shows which GitHub
  account asked, from what IP address and rough location. Each new site needs this, even if
  they've confirmed before. Only the person can do this step: you can't do it for them.
- Once confirmed, the PR merges by itself. The site is live at `https://<name>.hamsite.dev` about
  a minute later.
- Updates by the owner to an existing site, with the same callsign, need no confirmation. They merge
  once the checks pass.
- The owner gets an email (at their QRZ.com address) when the site goes live, each time it's
  updated (listing the changed files) and when it's removed.

Follow it with `gh pr view <number> --repo hamsite-dev/hamsite --comments` and
`gh pr checks <number> --repo hamsite-dev/hamsite`. The bot keeps **one** comment updated with a
table of checks:

| Bot says | What to do |
|---|---|
| Some things need fixing | Fix each listed problem in the same branch and push. It rechecks by itself. |
| One last step: confirm it's you | Open the Confirm link, sign in with GitHub, enter the emailed code. A new code can be sent from that page after 2 minutes (3 a day per callsign). |
| That name was just taken | Someone else's site with that name merged first. Rename the folder and push. |
| Callsign not found / needs correcting | Fix `callsign` in hamsite.json to match QRZ.com exactly. |
| No email address on QRZ.com | Add an email address on QRZ.com, then comment `/recheck`. Or ask in the PR for a maintainer to verify another way. |
| Waiting for you to confirm | The Confirm link hasn't been completed yet: see above. |
| Checks passed: a maintainer will take a look | Nothing: the site has a form, password field or redirect. A person will review it. |
| Almost there: a maintainer will take a quick look | Nothing: the GitHub account is under a week old, or was reported. A person looks, then it carries on. |
| Too many updates / Too many new sites for now | Wait: the comment says when to comment `/recheck`. New commits to the PR are fine meanwhile. |
| That name is reserved | Pick another name and rename the folder. |
| Callsign already in use | Another GitHub account uses that callsign. If it's theirs and they moved accounts: abuse@hamsite.dev. |
| This site belongs to another GitHub account | Only the account that created the site can change it (by account id, not just username). Pick another name in a new folder. |
| We can't email this callsign | The callsign's owner opted out of emails. Ask in the PR for a maintainer to verify another way. |
| Closed | The account isn't allowed (banned, or blocked by that callsign's owner), or the PR changed files outside `sites/`. |
| Something went wrong on our side | Not their fault: comment `/recheck` a bit later. |
| This pull request needs updating | `git fetch origin && git rebase origin/main && git push -f`. |

## Publishing from their own repository

For a user who keeps their site in their own repository (a GitHub Pages site, a static site
generator, any build) and wants it published to hamsite.dev on every push. The user-facing version
is the "Publish from your own repository" section of README.md
(https://hamsite.dev/help#publish-from-your-own-repository).

How it works: a workflow in their repository copies the site into `sites/<name>/` in their fork of
hamsite and opens (or updates) a PR. Updates to their own site merge by themselves.

Requirements: the site must already exist (created and confirmed once, as above), and the token
must belong to the GitHub account that owns it.

Setting it up, in the user's project repository:
1. Work out what to publish (`BUILD`) by looking at the repository:
   - `index.html` at the top and no build: `.`
   - Pages served from a folder, e.g. `docs/index.html`: `docs`
   - Jekyll (`_config.yml`, or Pages building Markdown): `_site`, with the
     `actions/jekyll-build-pages@v1` step
   - `package.json` with a build script: its output folder (Vite and Astro `dist`, Eleventy
     `_site`, Create React App `build`; check the config), with the npm step
2. Get the workflow:
   `mkdir -p .github/workflows && curl -fsSL https://raw.githubusercontent.com/hamsite-dev/hamsite/main/examples/hamsite.yml -o .github/workflows/hamsite.yml`
   Set `SITE` and `BUILD`, uncomment the build step if needed, and change `branches: [main]` if
   their default branch has another name.
3. The token: the user creates a classic token at https://github.com/settings/tokens/new with
   only the `public_repo` scope (fine-grained tokens can't open PRs on another account's repo),
   with an expiry date. They add it themselves, with `gh secret set HAMSITE_TOKEN` in their
   project (it prompts for the value) or under Settings → Secrets and variables → Actions. Never
   ask them to paste the token into the chat, and never write it into a file.
4. Commit and push the workflow. Follow it with `gh run watch`, then the PR it opens on
   hamsite-dev/hamsite (`gh pr list --repo hamsite-dev/hamsite --author <user>`). It can also be
   run by hand: `gh workflow run hamsite.yml`.

What it publishes: everything in `BUILD` except `hamsite.json` (kept as it is), names starting
with `.`, `.yml`/`.yaml`, `node_modules` and files without an extension (`LICENSE`, `CNAME`).
Deleted files are deleted on hamsite.dev too. Any other file the rules refuse fails the check:
keep it out of `BUILD`, or add an `--exclude` to the `rsync` line. "Nothing changed" means the
site is already up to date.

Things to tell them:
- Limits: 6 updates an hour and 30 a day per site, each run that changes something being one.
  If they push often, switch the workflow to its daily `schedule` (instructions in the file).
  Over the limit, the PR waits and goes through on a later run or `/recheck`.
- A GitHub Pages project site lives at `user.github.io/repo/`, but here it's at the root of
  `<name>.hamsite.dev`: links starting with `/repo/` break. Use relative links.
- Their GitHub Pages site keeps working: hamsite.dev gets its own copy.
- Each update emails them the list of changed files.

Without GitHub Actions, the same README section has a shell snippet to run on their computer
(git, gh and rsync).

## Getting a code email they didn't ask for

Someone opened a PR with their callsign. Nothing happens without the code, so they can just delete
it. To stop that GitHub account using their callsign, they use the **Block them** link in the
email (it asks them to type the callsign). To stop all emails from hamsite.dev, use the stop link
in the email.

## Removing a site

Delete the folder (`git rm -r sites/<name>`), commit, and open a PR the same way. Only the owner
can do this. It's merged by itself once the checks pass, with no need to confirm the callsign again.
In a browser: the folder's **…** menu → **Delete directory**.

## Don'ts

- Don't edit anything outside `sites/<name>/`, even to "fix" something. Suggest an issue instead.
- Don't put the user's email address, or anything secret, in the repository: everything is public.
- Don't set `owner` to anyone but the GitHub account opening the PR.
