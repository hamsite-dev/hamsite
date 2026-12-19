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

## Automate it

Once your site exists, updates can come straight from your own build: a pull request that only changes your own folder merges by itself, with nothing to confirm. (Creating a site still needs you once: the Confirm link and the emailed code.)

You need [git](https://git-scm.com), the [GitHub CLI](https://cli.github.com) (`gh auth login` once) and `rsync`.

**One time:** fork and clone this repository. `gh` names your fork `origin` and this repository `upstream`.

```sh
gh repo fork hamsite-dev/hamsite --clone
cd hamsite
```

**Each update:** copy your built site into your folder and open a pull request. Set `SITE` to your site's name and `BUILD` to the folder your build writes to.

```sh
SITE=my-project
BUILD=../my-project/dist

git fetch upstream
git switch -C "update-$SITE" upstream/main
rsync -a --delete --exclude hamsite.json "$BUILD"/ "sites/$SITE"/
git add "sites/$SITE"
git diff --cached --quiet && { echo "Nothing changed."; exit 0; }
git commit -m "$SITE: update"
git push --force -u origin "update-$SITE"
gh pr create --repo hamsite-dev/hamsite --head "$(gh api user --jq .login):update-$SITE" \
  --title "$SITE: update" --body "Automated update." \
  || echo "A pull request for this branch is already open: it now has these changes."
```

`--delete` removes files you've removed from your build; `hamsite.json` is always kept. Only the allowed file types above are accepted, so leave anything else out of your build folder.

<details>
<summary>From GitHub Actions, on every push to your project</summary>

Create a classic token at [github.com/settings/tokens](https://github.com/settings/tokens) with only the `public_repo` scope, and add it to your project's repository as an Actions secret called `HAMSITE_TOKEN`. The token's account must be your site's `owner`. Then add `.github/workflows/hamsite.yml` to your project:

```yaml
name: Publish to hamsite.dev
on:
  push:
    branches: [main]

jobs:
  publish:
    runs-on: ubuntu-latest
    env:
      GH_TOKEN: ${{ secrets.HAMSITE_TOKEN }}
      SITE: my-project   # your site's name
      BUILD: dist        # the folder your build writes to
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build   # your own build steps

      - name: Open a pull request on hamsite.dev
        run: |
          gh auth setup-git
          ME=$(gh api user --jq .login)
          git config --global user.name "$ME"
          git config --global user.email "$(gh api user --jq .id)+$ME@users.noreply.github.com"
          gh repo fork hamsite-dev/hamsite --clone --default-branch-only
          cd hamsite
          git fetch upstream
          git switch -C "update-$SITE" upstream/main
          rsync -a --delete --exclude hamsite.json "../$BUILD"/ "sites/$SITE"/
          git add "sites/$SITE"
          git diff --cached --quiet && { echo "Nothing changed."; exit 0; }
          git commit -m "$SITE: update"
          git push --force origin "update-$SITE"
          gh pr create --repo hamsite-dev/hamsite --head "$ME:update-$SITE" \
            --title "$SITE: update" --body "Automated update from ${{ github.repository }}." \
            || echo "Pull request already open: it now has these changes."
```
</details>

## If something isn't right

We comment on your pull request and say exactly what to fix. Fix it in the same pull request and the checks run again by themselves (or comment `/recheck`).

- **No code arrived?** Check your spam folder. On the code page you can ask for another after two minutes.
- **Got a code email you didn't ask for?** Delete it: nothing happens without the code. To stop that GitHub account using your callsign, use the **Block them** link in the email.
- **Brand-new GitHub account?** A person on the hamsite team takes a quick look first, then the Confirm link carries on. Nothing for you to do.
- **"Too many updates" or "too many new sites"?** To keep things fair there's a limit on updates to one site per hour and per day, and on new sites per day. The comment says when to comment `/recheck`. Bundle changes into fewer pull requests (the [automation](#automate-it) can run on a schedule rather than on every commit).
- **No email address on QRZ.com?** Add one there, then comment `/recheck`. If you can't, ask in the pull request.
- **Name taken?** Pick another and rename your folder. Only a site's owner can change it. Taken names are listed at [hamsite.dev/sites](https://hamsite.dev/sites).
- **Forms, password fields or redirects** on your site mean a person has a quick look before it goes live.

To remove your site: open your folder on GitHub, click **…** (top right) → **Delete directory**, then **Commit changes** (or **Propose changes**) and **Create pull request**. It's removed by itself once the checks pass.

Pull requests can only add or change one site, in its own folder. Anything else is closed automatically. To suggest a change to hamsite.dev itself, [open an issue](https://github.com/hamsite-dev/hamsite/issues/new).

## Rules

Keep it legal, about amateur radio, and non-commercial. No phishing, malware or anything that pretends to be someone else. Sites that break the [terms](TERMS.md) are removed. Report a problem to **abuse@hamsite.dev**.

## How it works

You open a pull request, our bot checks it, and you confirm it's you by signing in with GitHub and entering a code emailed to your QRZ.com address. Then it merges by itself and your site is live about a minute later.
