# variant-verdict
# Variant Verdict — GTIN grouping desk

A static, browser-based tool for reviewing GTIN grouping exports.

## Run locally

Open `index.html` in a modern browser. No build step or server is required.

## Deploy with GitHub Pages (using the GitHub website)

1. Sign in to GitHub and create a **new public repository** (for example, `variant-verdict`).
2. Keep **Add a README file** unchecked if you want to upload these files exactly as provided (either choice is fine).
3. Open the new repository.
4. Select **Add file → Upload files**.
5. Upload `index.html` and `README.md` from this package.
6. Scroll down and click **Commit changes**.
7. Open the repository's **Settings** tab.
8. In the left sidebar, select **Pages**.
9. Under **Build and deployment**, choose **Deploy from a branch**.
10. Set the branch to **main** and the folder to **/(root)**, then click **Save**.
11. Wait a minute or two. Refresh the Pages section; GitHub will show the published website URL.
12. Open that URL to use Variant Verdict.

## Updating the tool

Edit `index.html` locally, then in the GitHub repository choose **Add file → Upload files**, upload the updated `index.html`, and commit the change. GitHub Pages republishes automatically.

## Privacy and usage notes

- The current app reads the selected Wall-E `.html`, `.htm`, or `.mhtml` export in the browser.
- The app's interface states that files are processed in the browser and are not uploaded by the app.
- Do not upload customer/product exports or other private work data into the GitHub repository. Only upload the app files.
- The app's verdicts are automated suggestions. Review the displayed evidence and apply the relevant team SOP before making final grouping decisions.

## Files

- `index.html` — the complete standalone application.
- `README.md` — this deployment guide.
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing for this site.
