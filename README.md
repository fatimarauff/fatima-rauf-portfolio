# Fatima Rauf — Visual Designer Portfolio

A lightweight, editorial portfolio designed to turn LinkedIn and Upwork visitors into inquiries. The GitHub Pages version is completely static: no paid hosting, database, build service, or premium font is required.

## Quick start

The public website lives in `public/`.

### Preview locally

Option 1 — quickest: open `public/index.html` in your browser.

Option 2 — recommended (tests links exactly like a hosted site):

```bash
python -m http.server 8080 --directory public
```

Then visit `http://localhost:8080`.

You can also use the free **Live Server** extension in VS Code: right-click `public/index.html` and choose **Open with Live Server**.

## File map

```text
public/
├── index.html                     Homepage content and contact links
├── favicon.svg                    FR favicon placeholder
├── assets/
│   ├── site.css                   All homepage art direction and responsive styles
│   ├── site.js                    Reveals, cursor treatment, header and current year
│   ├── og-image-placeholder.svg   Social sharing preview placeholder
│   └── projects/                  Put optimized project images here
└── projects/
    ├── case-study.html            Reusable case-study layout
    ├── case-study.css             Case-study styles
    ├── case-study.js              Loads the selected project
    └── projects.js                All project details and case-study copy
```

## 1. Add your portfolio images

1. Export images as **WebP** or compressed **JPG**.
2. Aim for 1600–2200 px width for large artwork and keep most files below 400 KB.
3. Put them in `public/assets/projects/`.
4. In `public/index.html`, search for `Replace with project image`.
5. Replace the placeholder `<div class="project-visual ...">...</div>` with an image, for example:

```html
<div class="project-visual">
  <img
    src="assets/projects/regulatory-carousel.webp"
    alt="Three slides from a healthcare regulatory compliance carousel"
    loading="lazy"
    width="1800"
    height="1200"
  />
</div>
```

Add this small CSS rule to `public/assets/site.css` if needed:

```css
.project-visual > img { width: 100%; height: 100%; object-fit: cover; display: block; }
```

For case-study artwork, search `EDIT IMAGE` in `public/projects/case-study.html` and use paths beginning with `../assets/projects/`.

## 2. Edit your information and links

Use your editor's search feature for these labels:

- `EDIT CONTACT LINKS` — email and main LinkedIn button
- `EDIT SOCIAL LINKS` — LinkedIn, Behance and Upwork footer links
- `EDIT PORTRAIT` — replace the portrait placeholder
- `EDIT PROJECTS` — homepage titles, categories, years and thumbnails
- `EDIT CASE STUDIES HERE` — all case-study facts and copy
- `YOUR-` — every link that still needs your real username or email
- `20XX — update` — every placeholder year

Do not publish until every `YOUR-`, `add name`, `20XX`, and `Replace` placeholder has been reviewed.

## 3. Add another project

1. Open `public/projects/projects.js`.
2. Duplicate one project object and give it a unique lowercase slug such as `new-project`.
3. Update its title, category, facts, overview, challenge, approach and next-project fields.
4. In `public/index.html`, duplicate any `<a class="project ...">` block.
5. Change its link to `projects/case-study.html?p=new-project`.
6. Replace the thumbnail placeholder and its alt text.

The reusable case-study page automatically loads the matching project from `projects.js`, so no new case-study HTML file is required.

## 4. Replace the portrait

Put your portrait in `public/assets/`, then replace the block marked `EDIT PORTRAIT` in `public/index.html` with:

```html
<figure class="portrait-placeholder reveal">
  <img src="assets/fatima-portrait.webp" alt="Portrait of Fatima Rauf" loading="lazy">
</figure>
```

Add `width:100%; height:100%; object-fit:cover; display:block;` for that image in `site.css`.

## 5. Upload to GitHub

1. On GitHub, create a new **public** repository (for example, `fatima-rauf-portfolio`).
2. Upload this entire project, including the hidden `.github` folder.
3. Commit the files to the `main` branch.

Using Git on your computer instead:

```bash
git init
git add .
git commit -m "Build portfolio website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/fatima-rauf-portfolio.git
git push -u origin main
```

## 6. Enable GitHub Pages

This project already includes `.github/workflows/pages.yml`, which publishes only the optimized static `public/` folder.

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions** as the source.
4. Open the **Actions** tab and wait for “Deploy portfolio to GitHub Pages” to finish.
5. GitHub will show the free site URL in the Pages settings.

## 7. Update the website later

Edit the files, preview locally, then commit and push again:

```bash
git add .
git commit -m "Update portfolio projects"
git push
```

Every push to `main` automatically republishes the website.

## Before publishing: 5-minute checklist

- Replace every clearly labeled image and portrait placeholder.
- Replace placeholder project facts with accurate information.
- Add your real email, LinkedIn, Behance and Upwork links.
- Replace `assets/og-image-placeholder.svg` with a 1200 × 630 social image and update the Open Graph path if the filename changes.
- Write useful alt text describing the design shown, not just “project image.”
- Test every navigation, project and contact link on mobile and desktop.
- Keep focus outlines visible and preserve the reduced-motion rules.

## Design and technical notes

- Semantic HTML, skip navigation, labeled navigation and reduced-motion support are included.
- The layout uses system fonts for speed and zero external dependencies.
- The current year updates automatically.
- All animation is CSS/vanilla JavaScript and uses `IntersectionObserver`.
- The GitHub Pages deployment is static and free.
