# Overseer website

Public support and privacy pages for Overseer, an independent Android companion for Seerr. This repository contains the static website and hosts signed public download assets through GitHub Releases. Application source remains in its separate repository.

## Publishing

In repository **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/(root)**, and save. The site requires no build step or dependencies. `.nojekyll` disables Jekyll processing.

Default home: https://runic-system.github.io/overseer-website/

Privacy policy: https://runic-system.github.io/overseer-website/privacy/

Android and source/notices downloads: https://runic-system.github.io/overseer-website/downloads/

## Maintaining the site

- Edit `index.html` for the homepage and support contact.
- Edit `downloads/index.html` for the signed APK, installation guide, named source/notices assets and exact companion/APK checksums. Large source ZIPs are GitHub Release assets, not tracked Git files.
- Edit `privacy/index.html` for the policy; update its effective date when practices change.
- Shared responsive styling is in `assets/site.css`.
- Pages use relative links so they also work with an optional custom domain.
- Keep this repository limited to public website content. Do not add credentials, personal server information, private application source, or unsigned/test APKs.

No scripts, analytics, remote fonts, embedded media, or third-party assets are included. GitHub Pages processes visitors' network information as described in the published policy.

## Optional custom domain

The GitHub-provided address works without any DNS changes. To later use `overseer.runicsystems.net`, first verify the domain in GitHub, set the custom domain in Pages settings, then add the subdomain's CNAME at the DNS provider pointing to `runic-system.github.io` (no path). Preserve existing mail-related DNS records. Enable HTTPS after GitHub provisions the certificate.

See [GitHub's custom-domain instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## 0.2.4 publication gate

The `codex/downloads-0-2-4` branch prepares the page for release `v0.2.4`; it does not publish the release or deploy the site. **Do not merge this branch while the release is a draft.** Its final download links intentionally require the published release.

1. Review the saved draft and all four assets. Obtain the owner's explicit publication instruction.
2. Publish only the intended `v0.2.4` release in this repository. Keep the separate app-source repository private.
3. Download the published APK, matching companion, `INSTALL.md` and `SHA256SUMS.txt` without authentication; verify all four complete-file SHA-256 values against the reviewed draft. Do not deploy these pages if a link or checksum fails.
4. With the website update approved, merge this PR and verify the Pages deployment, phone-width layout, download links, privacy/support links and preserved 0.2.3 companion links.

The 0.2.3 release and its links are retained. No signing secrets, private application source, user data, analytics or scripts are added to the site. See the [continuation](docs/handoff.md) for exact staging and validation details.
