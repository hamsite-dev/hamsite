# hamsite.dev

Free hosting for amateur radio projects, at **yourproject.hamsite.dev**. Software, hardware, an antenna build, a club, a net: any name you like. Free for licensed radio amateurs.

See what others have built at **[hamsite.dev/sites](https://hamsite.dev/sites)**, a searchable index of every site.

## You need

- An amateur radio callsign, with your email address on your [QRZ.com](https://www.qrz.com/) page. This is only to confirm you're licensed.
- A free [GitHub](https://github.com/signup) account.

## Get your site

1. Go to **[hamsite.dev](https://hamsite.dev)** and fill in the form: the name you want, one line about the project, your GitHub username and your callsign.
2. GitHub opens with your site's file ready. Click **Commit changes** (or **Propose changes**), then **Create pull request**.
3. Our bot comments on your pull request with a **Confirm** link. Open it, sign in with GitHub, press **Email me the code**, and enter the 6-digit code we send to the address on your QRZ.com page.

That's it. Your site goes live by itself a minute or so later, with a simple placeholder page until you add your own.

<details>
<summary>Prefer to do it by hand?</summary>

Fork this repository and create one file, `sites/<name>/hamsite.json`, where `<name>` is the subdomain you want:

```json
{
  "owner": "your-github-username",
  "callsign": "M0ABC",
  "description": "A pocket-sized SDR for 2m and 70cm"
}
```

The description (10 to 200 characters) says what your site is about. It's shown in the index at hamsite.dev/sites. Then open a pull request.
</details>

## Add your own pages

Your folder, `sites/<name>/`, is your website. `index.html` is the home page. A starter page is in [`template/index.html`](template/index.html).

To add or change files in your browser:
1. Open your folder on GitHub: `github.com/hamsite-dev/hamsite/tree/main/sites/<name>`.
2. Click **Add file → Upload files** and drag your files in. Or open a file and click the pencil to edit it.
3. Click **Commit changes** (or **Propose changes**), then **Create pull request**.

Changes to your own site go live by themselves once the checks pass. You don't need to confirm again.

| Allowed | |
|---|---|
| Files | HTML, CSS, JavaScript, images, fonts, PDF, audio and video, logs and maps (ADIF, Cabrillo, CSV, KML, GPX) |
| Size | 5 MB a file, 25 MB and 1,000 files a site |
| Sites | Up to 10 each. Every new site is confirmed, even if you've done it before. |

## Publish from your own repository

Keep your site in your own repository, for example a GitHub Pages site, and have it published here every time you push. Each run opens a pull request that only changes your folder, and that merges by itself.

Before you start:
- **Your site must already exist** on hamsite.dev. [Create it](#get-your-site) first: that needs the Confirm link and emailed code once. Updates after that need nothing from you.
- **Publish with the GitHub account that owns the site**, the one that created it.

### With GitHub Actions

1. **Create a token.** Go to [github.com/settings/tokens/new](https://github.com/settings/tokens/new) and create a classic token with only the `public_repo` scope. A fine-grained token can't open pull requests on another account's repository. A classic token can push to all your public repositories, so give it an expiry date and keep it only as the secret below.
2. **Add it to your project.** In your repository: **Settings → Secrets and variables → Actions → New repository secret**, named `HAMSITE_TOKEN`.
3. **Add the workflow.** Copy [`examples/hamsite.yml`](examples/hamsite.yml) to `.github/workflows/hamsite.yml` in your project. Set `SITE` to your site's name, and `BUILD` and the build step from the table below. If your branch isn't called `main`, change it at the top.
4. **Push.** The workflow opens a pull request here, the bot checks and merges it, and you get an email listing the changed files. You can also run it from your repository's **Actions** tab (**Run workflow**).

| Your site | `BUILD` | Build step |
|---|---|---|
| Plain files (HTML, CSS, images) at the top of the repository | `.` | None |
| Plain files in a folder, such as `docs/` | `docs` | None |
| Jekyll, the GitHub Pages default | `_site` | Uncomment `jekyll-build-pages` |
| npm: Vite, Astro, Eleventy and so on | The folder it writes, often `dist` | Uncomment the npm lines |

**What gets published:** everything in `BUILD`, apart from names starting with `.`, `.yml` and `.yaml` files, `node_modules`, and files with no extension (`LICENSE`, `CNAME`). Your `hamsite.json` stays as it is. Files you delete are deleted here too. Any other file the [rules](#add-your-own-pages) don't allow makes the check fail, and its comment lists them: keep them out of `BUILD`, or add an `--exclude` for them to the `rsync` line in the workflow.

**Push a lot?** A site takes up to 6 updates an hour and 30 a day, and each run that changes something is one update. To publish once a day instead, swap the `push` lines in the workflow for the `schedule` lines. Over the limit, the pull request waits. It goes through on your next run after the time in its comment, or when you comment `/recheck`.

**Links:** your site is at the top of `name.hamsite.dev`. A GitHub Pages project site lives at `you.github.io/repo/`, so links starting with `/repo/` won't work here. Use relative links (`css/site.css`, `about.html`).

### From your computer

You need [git](https://git-scm.com), the [GitHub CLI](https://cli.github.com) (`gh auth login` once, as the site's owner) and `rsync`.

**Once:** fork and clone this repository. `gh` names your fork `origin` and this repository `upstream`.

```sh
gh repo fork hamsite-dev/hamsite --clone
cd hamsite
```

**Each update:** set `SITE` to your site's name and `BUILD` to the folder your site is in, then run:

```sh
SITE=my-project
BUILD=../my-project/dist

git fetch upstream
git switch -C "update-$SITE" upstream/main
rsync -a --delete --exclude hamsite.json --exclude '.*' "$BUILD"/ "sites/$SITE"/
git add -A "sites/$SITE"
git diff --cached --quiet && { echo "Nothing changed."; exit 0; }
git commit -m "$SITE: update"
git push --force -u origin "update-$SITE"
gh pr create --repo hamsite-dev/hamsite --head "$(gh api user --jq .login):update-$SITE" \
  --title "$SITE: update" --body "Automated update." \
  || echo "A pull request for this branch is already open: it now has these changes."
```

## Let Claude do it

This repository comes with a skill for [Claude Code](https://code.claude.com), [`.claude/skills/hamsite-site`](.claude/skills/hamsite-site/SKILL.md), that knows all of the above. Clone the repository, run `claude` in it, and ask: "make me a hamsite for my antenna project", "add these photos to my site", "why did my check fail?" or "publish my site from my own repository". It picks a free name, writes and checks your files against the rules, and opens the pull request. Confirming your callsign with the emailed code is still up to you.

Using another AI assistant? The skill is plain Markdown: point it at that file.

## If something isn't right

We comment on your pull request and say exactly what to fix. Fix it in the same pull request and the checks run again by themselves (or comment `/recheck`).

- **No code arrived?** Check your spam folder. On the code page you can ask for another after two minutes.
- **Got a code email you didn't ask for?** Delete it: nothing happens without the code. To stop that GitHub account using your callsign, use the **Block them** link in the email.
- **Brand-new GitHub account?** A person on the hamsite team takes a quick look first, then the Confirm link carries on. Nothing for you to do.
- **"Too many updates" or "too many new sites"?** To keep things fair there's a limit on updates to one site per hour and per day, and on new sites per day. The comment says when to comment `/recheck`. Bundle changes into fewer pull requests ([publishing from your own repository](#publish-from-your-own-repository) can run once a day rather than on every push).
- **No email address on QRZ.com?** Add one there, then comment `/recheck`. If you can't, ask in the pull request.
- **"Callsign already in use"?** A callsign can only be used by one GitHub account. Moved to a new account? Email abuse@hamsite.dev.
- **Giving your site to someone else?** Email abuse@hamsite.dev or [open an issue](https://github.com/hamsite-dev/hamsite/issues/new): a maintainer moves it. `owner` can't be changed in a pull request.
- **Name taken?** Pick another and rename your folder. Only a site's owner can change it. Taken names are listed at [hamsite.dev/sites](https://hamsite.dev/sites).
- **Forms, password fields or redirects** on your site mean a person has a quick look before it goes live.

To remove your site: open your folder on GitHub, click **…** (top right) → **Delete directory**, then **Commit changes** (or **Propose changes**) and **Create pull request**. It's removed by itself once the checks pass.

Pull requests can only add or change one site, in its own folder. Anything else is closed automatically. To suggest a change to hamsite.dev itself, [open an issue](https://github.com/hamsite-dev/hamsite/issues/new).

## Rules

Keep it legal, about amateur radio, and non-commercial. No phishing, malware or anything that pretends to be someone else. Sites that break the [terms](TERMS.md) are removed. Report a problem to **abuse@hamsite.dev**.

## How it works

You open a pull request, our bot checks it, and you confirm it's you by signing in with GitHub and entering a code emailed to your QRZ.com address. Then it merges by itself and your site is live about a minute later.
