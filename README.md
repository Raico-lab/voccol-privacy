# voccol-privacy (GitHub Pages)

This is a dedicated public repository for the VOCCOL Privacy Policy.

Goal:
- Keep the main VOCCOL app repository private.
- Publish a stable Privacy Policy URL for AdMob UMP and store review metadata.
- Use free GitHub Pages hosting with minimal maintenance.

## Recommended Repository Structure

For a GitHub Pages-only repository, use repository root deployment for simplicity.

- `index.html` (privacy page)
- `README.md` (setup and maintenance notes)

Recommendation: `/(root)` deployment.

Reason:
- Fewer moving parts than `/docs`.
- Easier onboarding and fewer configuration mistakes.
- Best fit for a repository that only serves one static page.

Note:
- In this private VOCCOL repo, files currently exist under `docs/`.
- When creating the public `voccol-privacy` repo, copy `docs/index.html` and this README to repository root.

## GitHub Pages Enable Steps

1. Create a new public repository named `voccol-privacy`.
2. Add `index.html` and `README.md` to repository root.
3. Push to `main`.
4. Open GitHub repository **Settings**.
5. Open **Pages**.
6. Under **Build and deployment**:
  - Source: **Deploy from a branch**
  - Branch: **main**
  - Folder: **/(root)**
7. Click **Save**.
8. Wait for build/deploy completion and confirm published status in Pages.

Alternative:
- You can use `/docs`, but for this repo type it adds unnecessary structure.

## Public URL Example

- `https://<github-username>.github.io/voccol-privacy/`

Use this URL as your Privacy Policy URL after deployment.

## How to Use This URL

Set the published URL in:

- AdMob -> Privacy & messaging -> Privacy Policy URL
- Any app listing metadata requiring a Privacy Policy URL (including Apple review fields as needed)

## AdMob Privacy & Messaging Checklist

1. Open AdMob Privacy & messaging.
2. Set the Privacy Policy URL to your GitHub Pages URL.
3. Ensure your message/form is published for the target app.
4. Verify the app ID used by your build matches the app configured in AdMob.

## Placeholder Values to Replace Before Publishing

In `index.html`, replace:

- App name: `VOCCOL` (or your final app name)
- Effective date: `2026-05-24` (or current date)
- Contact email: `privacy@your-domain.example`

## Future Custom Domain (Optional)

When ready:

1. Create a `CNAME` file in repository root (example: `privacy.example.com`).
2. Set the custom domain in GitHub Pages settings.
3. Configure DNS records for GitHub Pages.

This repository structure remains compatible with both GitHub URL and custom domain operation.
