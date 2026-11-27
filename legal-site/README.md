# ROB RUN OPS Legal Center

This directory is a standalone static website for the Discord bot’s legal documents. Its HTML, CSS and local branding image run directly on GitHub Pages. The legal text is a draft awaiting owner confirmation.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | Legal Center and document links |
| `terms.html` | Terms of Service |
| `privacy.html` | Privacy Policy |
| `styles.css` | Shared responsive and print styles |
| `assets/rob-run-ops-logo.webp` | Optimized copy of the public ROB RUN OPS bot avatar |
| `.nojekyll` | Serves the static files directly |
| `README.md` | Review and deployment instructions |

## Owner review before upload

- Confirm the public legal name of the individual or organization running the bot, country of establishment, and contact details for privacy requests, support and abuse reports. Add a contact address, data protection officer or representative where applicable. If using App Discovery, confirm a public Discord support server invite.
- Confirm whether the GDPR applies, the legal basis for each activity and the legitimate-interest assessments where relied on. Confirm the effective date and how the operator will notify users of material changes. Review the terms and liability language for the operator’s jurisdiction.
- Confirm the bot hosting and backup providers, processing locations, provider agreements, and any international transfer mechanisms. Include the applicable safeguards and how users can obtain a copy where required. Confirm encryption at rest for bot data, log storage and backups.
- Confirm retention and rotation for all backups and copies, including provider snapshots if used. Confirm the records the Ko-fi creator can access or keeps separately, the enabled checkout providers, relevant legal bases and retention for donor and support records.
- Replace the pending language on all three pages with confirmed facts. Add the effective date, update the contact and request instructions, and remove the draft notices and draft `robots` meta tags after review. The draft tags only guide search engines and do not provide access control.

## Bot findings to address before public rollout

1. **Provide an accessible privacy and reporting route.** Publish the finalized Privacy Policy URL in the Discord Developer Portal and make it easy to find from the bot, for example through `/help` or `/privacy`. Establish a monitored, private route for access, correction and erasure requests and a route for reporting abuse. The current bot has no general user-facing request route or self-service export, correction or deletion command. Discord requires an accessible way to request correction and deletion. An in-bot command for automated erasure is one option, not the only way to meet that requirement. [Discord Developer Terms, section 5](https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service) · [Discord Developer Policy](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy)
2. **Test the operator workflow.** Document how to verify a requester proportionately and locate, export, correct or delete their records and managed posts. Cover RSVPs, tracker actor references, audit and confirmation records, accessible Discord posts, and records retained in logs or backups. Refresh affected announcements and make sure deleted records cannot reappear after a restore. Add a controlled guild data purge for authorized requests and a shutdown data deletion procedure. Built-in RSVP removal, conflict deletion and departed-server cleanup cover specific cases. [GDPR, articles 12–22](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
3. **Bound exceptional retention.** Keep the configured cleanup criteria under review. Closed conflicts with pending updates and held or failed flows can outlast routine cleanup. Add a review deadline for these exceptions and remove obsolete conflict fields when they no longer serve a purpose. Database cleanup and Discord post removal are separate operations.
4. **Verify storage protection.** The audit confirmed access restrictions on the live database and checked local backup integrity. It did not establish encryption at rest for the database, operational logs or backups. Confirm it with the hosting provider or implement it, including for snapshots, before treating this requirement as satisfied. Document backup expiry, controlled access and how to reapply deletions before restoring service. Keep a response procedure for potential unauthorized access to Discord API data. [Discord Developer Terms, sections 5 and 9](https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service) · [GDPR, articles 32–34](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
5. **Review App Verification and Discovery separately.** Discord requires verification to scale beyond 100 servers. In the Developer Portal, follow the App Verification checklist, including verification of the owning development team’s owner. This bot uses the non-privileged Guilds intent. Discord assesses privileged-intent access separately. For App Discovery, confirm the current portal requirements, public terms and privacy links, support server, and eligibility of the bot’s copy, game references, images and news posts under its content rules. These pages do not establish approval. [App Verification](https://support-dev.discord.com/hc/en-us/articles/23926564536471-How-Do-I-Get-My-App-Verified) · [Privileged intents](https://support-dev.discord.com/hc/en-us/articles/40281523410967-Changes-to-Privileged-Intent-Access-for-Discord-Apps) · [App Discovery policy](https://support-dev.discord.com/hc/en-us/articles/9489299950487-App-Discovery-Content-Requirements-Policy) · [App profile requirements](https://support-dev.discord.com/hc/en-us/articles/6378525413143-App-Directory-App-profile-pages)

## Manual GitHub Pages deployment

1. After approving the final documents, create a new public repository named `rob-run-ops-legal`. Use the GitHub account or organization that should own the site.
2. Upload the **contents** of `legal-site/` to the root of `main`, including the hidden `.nojekyll` file and the `assets/` directory. Check the repository file list before committing. Keep bot code, settings, credentials, databases, backups and logs out of the public repository and its Git history.
3. In **Settings → Pages**, select **Deploy from a branch**, then **main** and **/ (root)**. Save. Check the deployment result and enable **Enforce HTTPS** when available.
4. Open the published Legal Center and both document URLs in a signed-out browser. GitHub Pages project URLs normally use `https://<github-owner>.github.io/rob-run-ops-legal/`. Verify the logo, navigation, contact links and effective date at the published URLs.
5. In the ROB RUN OPS Discord Developer Portal application, enter the published `terms.html` and `privacy.html` URLs in the corresponding terms and privacy fields. Link the final pages and request route from the bot. If enabling Discovery, complete the support and profile checklist separately.

Read the [GitHub Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) and [branch publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Policy references reviewed on 27 November 2026

- [Discord Developer Terms of Service](https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service) · [Discord Developer Policy](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy)
- [GDPR full text](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/) · [European Data Protection Board guide to individuals’ rights](https://www.edpb.europa.eu/sme/be-compliant/respect-individuals-rights_en)
- [Ko-fi Privacy Policy](https://more.ko-fi.com/privacy) · [Ko-fi supporter data](https://help.ko-fi.com/hc/en-us/articles/360009392953-What-information-do-supporters-share-Public-private-options) · [GitHub Pages visitor information](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)

Recheck the current source policies and application requirements before publication.
