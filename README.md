# Akash Kumar Nayak: Portfolio

A 3D interactive portfolio (Three.js hero, project showcase, skills, certificates, contact form, rule-based chatbot).
It is a single static page: `index.html`. No build step is needed.

## Deploy on GitHub Pages
1. Create a new GitHub repository (for example `portfolio`).
2. Upload everything from this folder (`index.html`, `assets/`, `.nojekyll`, `README.md`).
3. Open **Settings > Pages**, set **Source** to `Deploy from a branch`, choose `main` and `/ (root)`, then **Save**.
4. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Edit your content
Open `index.html` and look for the `const D={...}` block near the top of the `<script>` (and the `Object.assign(D,{...})` block right after it). It holds:
- `title`, `intro`, `about`, `typed` (hero typing lines)
- `email`, `phone`, `linkedin`, `github`
- `exp` (experience), `projects`, `edu`, `edu2`, `certs`, `skills`

Things still to fill in:
- Certificate verification links: `certs[].url`
- Live demo links: `projects[].demo`
- Remaining projects (the page says "20+ projects", but only the featured ones have cards)
- Preview images are embedded as base64 in `PIC`, `POSTER` and `CERT`; replace those strings to change them

## Notes
- The "Download resume" button saves the PDF embedded in the page. The same PDF is in `assets/resume/`.
- Three.js loads from cdnjs and fonts from Google Fonts, so the page needs internet access.
- The contact form opens the visitor's email app. For direct delivery to your inbox, connect a service such as Formspree.
- The chatbot answers from the data in `D`; it is not an AI model.
- Your phone number and email are public on the page.
