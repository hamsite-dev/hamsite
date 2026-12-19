---
name: hamsite-site
description: Create, update or remove a site on hamsite.dev (free hosting for amateur radio projects) and open the pull request for it. Use whenever someone in this repository wants a site at <name>.hamsite.dev, wants to add or change pages on their site, build a project/club/station page for it, remove it, or asks how to submit, why their hamsite PR check failed, or what to do next. Covers choosing a free name, hamsite.json, the file rules, self-checking, forking and opening the PR with gh, the GitHub sign-in and QRZ email code confirmation, and reading the bot's comment.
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
  an email address they can read**, or the confirmation code can't be sent.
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
GitHub username: letters, digits and single hyphens, up to 39 characters). `callsign` is in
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
  it, sign in with GitHub (the same account that opened the PR), and enter the 6-digit code
  emailed to the address on their QRZ.com page (check spam too). Nothing is emailed until they've
  signed in. Each new site needs this, even if they've confirmed before.
- Once confirmed, the PR merges by itself. The site is live at `https://<name>.hamsite.dev` about
  a minute later.
- Updates by the owner to an existing site, with the same callsign, need no confirmation. They merge
  once the checks pass.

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
| a maintainer will take a look | Nothing: the site has a form, password field or redirect. A person will review it. |
| belongs to someone else | That name is taken. Only its owner can change it. Pick another name in a new folder. |
| This pull request needs updating | `git fetch origin && git rebase origin/main && git push -f`. |

## Automating updates

If the user wants their site published from their own repository (a GitHub Pages site, a build,
CI), use the "Publish from your own repository" section of README.md
(https://hamsite.dev/help#publish-from-your-own-repository). In short:

- The site must already exist (created and confirmed once), and the PRs must come from the GitHub
  account that owns it: it's checked by account id. Then each update PR merges by itself.
- GitHub Actions: copy `examples/hamsite.yml` to `.github/workflows/hamsite.yml` in their
  project, set `SITE` and `BUILD` (`.` for plain files at the top, `docs`, `_site` for Jekyll with
  the `jekyll-build-pages` step, or the npm build's output folder), and add a classic token with
  only `public_repo` as the secret `HAMSITE_TOKEN`. Fine-grained tokens can't open PRs on
  another account's repo.
- The workflow skips dotfiles, `.yml`/`.yaml`, `node_modules` and files without an extension;
  anything else the rules refuse fails the check: exclude it from `BUILD`.
- Update limits (6 an hour, 30 a day per site): if they push often, switch the workflow to its
  daily `schedule`.
- Project Pages sites linking to `/repo/...` need relative links: the site is at the root here.
- From their own computer: the shell snippet in the same README section.

## Removing a site

Delete the folder (`git rm -r sites/<name>`), commit, and open a PR the same way. Only the owner
can do this. It's merged by itself once the checks pass, with no need to confirm the callsign again.
In a browser: the folder's **…** menu → **Delete directory**.

## Don'ts

- Don't edit anything outside `sites/<name>/`, even to "fix" something. Suggest an issue instead.
- Don't put the user's email address, or anything secret, in the repository: everything is public.
- Don't set `owner` to anyone but the GitHub account opening the PR.
