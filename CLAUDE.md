# hamsite.dev

This repository is free static hosting for amateur radio projects at `<name>.hamsite.dev`, for
licensed radio amateurs. The name can be anything; the callsign only proves the person is
licensed. Each site is a folder in `sites/`. Users add or change their site with a pull request,
which is checked and merged automatically.

**Use the `hamsite-site` skill** (`.claude/skills/hamsite-site/SKILL.md`) when the user wants to
create, update or remove a site, publish it automatically from their own repository (GitHub
Pages, a build, GitHub Actions), asks how to submit, why a check failed, or about a code email.
It has the exact steps.

The essentials, in case you go no further:
- Only change files inside the user's own `sites/<name>/` folder. PRs from non-maintainers that
  touch anything else are closed automatically. One site per PR.
- A site needs `sites/<name>/hamsite.json` with `owner` (the GitHub account opening the PR),
  `callsign` (in capitals, as on QRZ.com) and `description` (what the site is about, 10 to 200
  characters). `index.html` and other static files are optional.
- A site's owner can't be changed in a PR, and a callsign can only be used by one GitHub account.
- Check the rules in the skill before opening the PR; the PR check reports anything wrong.
- For a new site, the user opens the Confirm link the bot comments, signs in with GitHub, presses
  **Email me the code** and enters the code sent to the address on their QRZ.com page. Only they
  can do this. Updates to their own site need no confirmation.
- To publish from their own repository: `examples/hamsite.yml` and the "Publish from your own
  repository" section of README.md. Never handle their token: they add it as a secret themselves.

This public repository holds only the sites and user docs (README, TERMS, `template/`,
`examples/`, the skill). How hamsite.dev runs lives in a private repository maintained by the
hamsite team. `.github/` here is maintainer-only.
