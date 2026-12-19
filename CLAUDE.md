# hamsite.dev

This repository is free static hosting for amateur radio projects at `<name>.hamsite.dev`, for licensed radio amateurs. The name can be anything; the callsign only proves the person is licensed.
Each site is a folder in `sites/`. Users add or change their site with a pull request, which is
checked and merged automatically.

**If the user wants to create, update or remove a site, or asks how to submit one, use the
`hamsite-site` skill** (`.claude/skills/hamsite-site/SKILL.md`). It has the exact steps.

The essentials, in case you go no further:
- Only change files inside the user's own `sites/<name>/` folder. PRs from non-maintainers that
  touch anything else fail automatically.
- A site needs `sites/<name>/hamsite.json` with `owner` (the GitHub account opening the PR),
  `callsign` (in capitals, as on QRZ.com) and `description` (what the site is about, 10 to 200
  characters, required). `index.html` and other static files are optional.
- Check the rules in the skill before opening the PR; the PR check reports anything wrong.
- After the PR is opened, the user opens the Confirm link the bot comments, signs in with GitHub, and enters the code emailed to the address on their QRZ.com page.

This public repository holds only the sites and user docs (README, TERMS, `template/`, `examples/`, the
skill). How hamsite.dev runs lives in a private repository maintained by the hamsite team.
`.github/` here is maintainer-only.
