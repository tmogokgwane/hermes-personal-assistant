# Hermes Personal Assistant — public website

Static homepage, privacy policy and terms of use for **Hermes Personal Assistant**, an independently operated personal deployment of Hermes Agent. Not affiliated with Nous Research.

This site exists so the Google OAuth app ("Hermes Personal Assistant" Google Cloud project) has a valid public homepage, privacy policy and terms of service URL. It contains no application code, credentials or server details.

## Live URLs

| Page | URL |
|---|---|
| Homepage | https://tmogokgwane.github.io/hermes-personal-assistant/ |
| Privacy Policy | https://tmogokgwane.github.io/hermes-personal-assistant/privacy.html |
| Terms of Use | https://tmogokgwane.github.io/hermes-personal-assistant/terms.html |

## Files

| File | Purpose |
|---|---|
| `index.html` | Application homepage |
| `privacy.html` | Privacy policy (linked from the homepage, as Google requires) |
| `terms.html` | Terms of use |
| `assets/css/style.css` | Shared dark-theme stylesheet |
| `.nojekyll` | Tells GitHub Pages to serve files as-is, without Jekyll |
| `README.md` | This file |

Plain HTML5 and CSS3. No JavaScript, frameworks, analytics, cookies, external fonts or external scripts.

## Deployment

GitHub Pages serves the site from the `main` branch, repository root (`/`).

To re-enable or check it:

1. Open https://github.com/tmogokgwane/hermes-personal-assistant/settings/pages
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set **Branch** to `main` and folder to `/ (root)`, then click **Save**.
4. Tick **Enforce HTTPS** once it becomes available.

Every push to `main` redeploys automatically, usually within 1–2 minutes. Check progress under the repository's **Actions** tab ("pages build and deployment").

## Updating content

1. Edit the HTML file.
2. Update the "Last updated" date on `privacy.html` or `terms.html` if their content changed.
3. Commit and push to `main`.
4. Open the live URL and confirm the change.

Keep these in step with the Google OAuth configuration:

- If OAuth scopes change, update the scope table in `privacy.html` **before** changing scopes in Google Auth Platform.
- Do not change the page URLs. They are registered in Google Auth Platform → Branding.

## Google Auth Platform values

| Field | Value |
|---|---|
| App name | Hermes Personal Assistant |
| User support email | tmogokgwane@gmail.com |
| Application home page | https://tmogokgwane.github.io/hermes-personal-assistant/ |
| Application privacy policy link | https://tmogokgwane.github.io/hermes-personal-assistant/privacy.html |
| Application terms of service link | https://tmogokgwane.github.io/hermes-personal-assistant/terms.html |
| Authorized domain | tmogokgwane.github.io |
| Developer contact email | tmogokgwane@gmail.com |

`github.io` is on the Public Suffix List, so the top private domain for this site is `tmogokgwane.github.io`, not `github.io`.

## Statements in the privacy policy the owner must keep true

These are written as facts on the live page. If any stops being true, edit `privacy.html`:

1. OAuth token files on the server have restricted permissions (for example `chmod 600`, owned by the service user).
2. Server backups that include Hermes data are encrypted.
3. AI provider accounts are set so submitted data is **not** used for model training.
4. The promotional cleanup workflow only moves mail to Trash and never empties Trash or calls the Gmail permanent-delete API.
5. Only the owner's Google account is authorised.

## Security rules for this repository

Never commit: OAuth client secrets or `client_secret*.json`, OAuth tokens, Telegram bot tokens, SSH keys, VPS IP addresses or hostnames, Hermes configuration files, or any Gmail or Calendar content.
