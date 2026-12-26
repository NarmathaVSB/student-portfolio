# My Student Portfolio — Static Cloud Website

**Live website:** `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`  
**GitHub repository:** `https://github.com/YOUR-USERNAME/YOUR-REPOSITORY`

> Replace both example links above after creating your public repository and enabling GitHub Pages.

## Website pages
- `index.html` — home page
- `about.html` — about and learning interests
- `contact.html` — contact information (replace the sample details)
- `404.html` — custom not-found page
- `style.css` — responsive styling for desktop and mobile

## Hosting and CDN explanation
This is a static website, so its pages are pre-built HTML, CSS, and other files. There is no server-side application code or database to run for each visitor. GitHub Pages publishes the files from this repository and serves them over HTTPS. GitHub's edge delivery infrastructure caches and delivers the static files from locations closer to visitors, reducing latency and improving availability. The browser downloads the HTML and CSS and renders the page on the visitor's device.

## What happens when I push a change?
1. I edit a website file and commit the change.
2. I push the commit to the configured GitHub branch (usually `main`).
3. GitHub Pages detects the repository update and starts a deployment.
4. After the deployment completes, the updated files are published to the website.
5. A visitor who reloads the page receives the latest published version; cached copies may take a short time to refresh.

## Deploy with GitHub Pages
1. Create a **public** repository on GitHub. A repository name such as `student-portfolio` is fine.
2. Upload all files in this folder to the repository's root (not inside another nested folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for the Pages deployment to finish. GitHub displays the published URL in **Settings → Pages**.
7. Open the URL and confirm it begins with `https://`.

## Testing checklist
- [ ] Home, About, and Contact pages load.
- [ ] Open the site on a phone or use browser device emulation; confirm the layout fits.
- [ ] Open a made-up path such as `/this-page-does-not-exist`; confirm the custom 404 page appears.
- [ ] Make a small text change, commit and push it; record the time until the live site shows the change.
- [ ] Add the actual live website URL at the top of this README.

## Deployment record
- Deployment provider: GitHub Pages
- Repository URL: Add your public repository URL
- Live HTTPS URL: Add the URL shown in GitHub Pages settings
- Test commit: Add commit message
- Update propagation time: Record your measured time after testing

## Run locally
Open `index.html` in a browser. No build tools or package installation are required.
