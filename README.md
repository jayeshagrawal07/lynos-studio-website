# Lynos Studio website

This is a static website. `index.html` is the entry point expected by GitHub Pages, `favicon.png` is the Lynos tab icon, and `social-preview.png` is used for link previews. No build step or dependencies need to be installed.

## Publish with GitHub Pages

1. Create a GitHub repository and add `index.html` to its root.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select the `main` branch and `/(root)`.
4. Save and open the Pages URL shown in the settings.

The page loads Tailwind CSS and fonts from third-party CDNs, so those services must be reachable for the full styling and typography.

## Form behavior

The idea submissions are stored in the visitor's browser, not sent to a server. The contact form prepares a message for copying; it does not deliver email. Connect a backend or form service before relying on either form to collect submissions.
