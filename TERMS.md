# Terms

hamsite.dev is free hosting for amateur radio projects, run by volunteers, for licensed radio amateurs. By opening a pull request you agree to these terms.

## Who can have a site

You must hold the amateur radio callsign you use, and be able to receive email at the address on its QRZ.com page. Each new site is confirmed that way.

## What's allowed

Amateur radio projects and sites: software, hardware, antennas, clubs, contests, nets, logs, your station, and so on.

## What isn't

- Anything illegal where you or the visitor are.
- Phishing, malware, or collecting passwords or payment details.
- Pretending to be another person, club or organisation.
- Hate, harassment, or adult content.
- Advertising-led or commercial sites, spam, or SEO link farms.
- Using a site only to redirect elsewhere.
- Anything that harms the service or other sites, or gets around these rules.

## Removal

We can remove any site, at any time, without notice, if we think it breaks these terms or harms the service. Sites whose owner can no longer be reached, or whose callsign is no longer valid, may be removed. You can remove your own site whenever you like by deleting its folder.

## No guarantees

The service is provided as it is, with no promise that it will be available, or keep your files. Keep your own copy of your site.

## Your data

- **Public:** your site's name, its files, your callsign and your GitHub username (they're in the hamsite repository on GitHub), and the record of who confirmed the site and when (`verify.hamsite.dev/records/<name>`).
- **Signing in with GitHub:** we only learn your GitHub username and its numeric id. We ask for no permissions, and throw the sign-in token away at once.
- **Not public:** we look up your email address on QRZ.com to send you the confirmation code, and to tell you when your site goes live, is updated or is removed, through our email provider (Resend). We keep the address for up to an hour to do that, plus a one-way keyed hash of it so we can tell if it changes. It is never shown to anyone. If you'd like those site emails to go somewhere else, or not at all, ask us. Confirmation codes go to your QRZ.com address, or, if QRZ.com doesn't give one out, to an address we've checked with you. Every email has a link to stop any more being sent to your callsign.
- **Asking for a code:** the email with the code goes to the callsign's owner, and says which GitHub user asked for it, the IP address the request came from, and roughly where that is. So if it wasn't them, they can see who did, and block that GitHub account from using their callsign. We don't keep the IP address. If they block it, we keep the callsign and the GitHub account's username and id, and tell the hamsite team.
- **The human check** on the confirmation page is Cloudflare Turnstile, which checks your browser is a person's.
- Cloudflare, which hosts the sites, sees visitors' requests as any web host does. We don't add any tracking.

## Reporting

Email **abuse@hamsite.dev**, or open an issue in this repository.
