# Vellisora privacy policy

This folder is the complete source for the public privacy page. Keep it at the **root of the public release repository** as `privacy-policy/`. Do not put these files among the five signed `v1.1.0` release assets.

## Fill in the contact details

Before publishing, edit `index.html` and replace every occurrence of:

- `REPLACE_WITH_PUBLISHER_LEGAL_NAME`
- `REPLACE_WITH_PUBLISHER_BUSINESS_ADDRESS`
- `REPLACE_WITH_PRIVACY_EMAIL`

Use the publisher's actual legal identity and business address and a monitored privacy email. Check the policy against the release you distribute, especially the live Cloudflare diagnostics service and Massive integration. Obtain legal review for the places where you distribute the app. Never publish the placeholder text.

## Publish this one folder with GitHub Pages

GitHub Pages does not offer an arbitrary folder such as `/privacy-policy` as a branch publishing source. It accepts the branch root or `/docs`. To keep **everything in this one folder on the repository's default branch**, publish a split of this folder to a dedicated `gh-pages` branch:

1. Copy this whole `privacy-policy/` folder into the root of a local clone of the **public release repository**.
2. Make the contact edits, then commit and push the folder to the repository's existing default branch. Replace `main` below if your default branch has another name:

   ```powershell
   git add privacy-policy
   git commit -m "Add Vellisora privacy policy"
   git push origin main
   ```

3. From the repository root, publish just this folder:

   ```powershell
   git subtree push --prefix privacy-policy origin gh-pages
   ```

4. In the public repository, choose **Settings → Pages → Build and deployment → Deploy from a branch → `gh-pages` → `/(root)` → Save**. The Pages URL shown there will open the privacy policy directly. Confirm it works in a private browser window, then link that URL from the release description or app help.

For later policy edits, commit and push the updated folder to the default branch, then run the `git subtree push` command again. If `gh-pages` already hosts another site or has unrelated commits, inspect it before using this branch: a subtree push may be rejected, and deploying this folder alone would replace that site's published content. Use an existing Pages workflow or a separate site branch instead.

The site uses no JavaScript, cookies, analytics, build dependencies, or third-party fonts. `.nojekyll` is included so GitHub Pages serves the static HTML as-is.
