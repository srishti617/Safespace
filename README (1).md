# SafeSpace

SafeSpace is a small, browser-only cybersecurity awareness website. It gives students a friendly place to check common URL warning signs, get a rough password strength estimate, and keep a personal security habit check-in.

## Files

- `index.html` — page structure and the interactive JavaScript
- `style.css` — responsive styling
- `README.md` — project and publishing notes

## Run it locally

Open `index.html` in a modern browser. No build step, server, API key, or dependency installation is needed. The font loads from Google Fonts; the site still works with a system font if that service is unavailable.

## Publish with GitHub Pages

1. Create a GitHub repository and add these three files to its root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site and use the URL shown in the Pages settings.

## What the tools do

- **Link checker:** flags a few visible patterns such as non-HTTPS links, URL shorteners, IP-address hosts, encoded international domains, and unusually deep subdomains. It does not visit or query the link.
- **Password checkup:** estimates strength from length and character variety. It does not save or transmit the entered text. For privacy, use a made-up sample rather than a password you actively use.
- **Security reset:** lets the visitor check off four habits. Progress is stored in browser `localStorage` on that device and can be cleared with the browser's site data.

## Important limits

This is an educational helper, not a malware scanner or a guarantee that a link or password is safe. A clean result only means that these simple local checks found no listed warning signs. Do not enter passwords you currently use, and verify unexpected requests through a trusted, separate channel.
