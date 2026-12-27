# Kshitij Shankar — Data Analyst Portfolio

A complete, serverless, single-page portfolio built with **HTML5 and CSS3 only** — zero JavaScript, zero frameworks, zero build step, and zero external image or icon dependencies.

## Features

- **Data Aurora Theme**: Dark by default with a CSS-only light theme toggle (`checkbox` + `:has()`), full CSS custom property tokens, glassmorphism cards with gradient borders, and WCAG AA contrast in both themes.
- **3D & Motion Effects**: Animated aurora blobs, perspective grid, CSS floating particles, rotating 3D tech cube with tilted orbit rings, decorative 3D isometric rising bar chart (no data values), 3D card tilt, project flip cards (desktop hover/focus; tap-to-expand on mobile), typing role loop, and `@supports`-guarded scroll-progress and scroll-reveal animations. Honors `prefers-reduced-motion: reduce`.
- **CSS-Only Interactivity**:
  - Sticky glass navigation with smooth scroll and mobile hamburger menu
  - Dark/light theme toggle
  - Project category filter tabs: **All (13)**, **SQL (4)**, **Python (4)**, **Web (2)**, **Power BI (1)**, **R (1)**, **C++ (1)**
  - Skill category tabs and expandable `<details>`/`<summary>` accordions
  - Expandable work experience timeline and project details panels
  - Hover/focus tooltips on skill chips and a back-to-top button
- **Custom Inline SVG & CSS Charts**: Bespoke inline SVG illustrations for project cards, pure-CSS donut chart for Telecom Customer Churn (`20.37%` churned / `79.63%` retained), and animated CSS ring charts for IMDb Sentiment Analysis (`89.2%` accuracy, `88.2%` precision, `90.6%` recall, `89.4%` F1).

## File Structure

```text
.
├── index.html
├── css/
│   ├── base.css           # Design tokens, reset, typography, light theme
│   ├── layout.css         # Background aurora, header, grids, footer
│   ├── components.css     # Glass cards, 3D cube, charts, tabs, accordions
│   ├── animations.css     # Keyframes, scroll timelines, reduced-motion rules
│   └── responsive.css     # Mobile-first breakpoints (360–1440px)
├── assets/
│   ├── Kshitij_Shankar_Resume.pdf
│   ├── profile.png
│   └── projects/          # 13 project dashboard screenshots
└── README.md
```

> **Note:** `Kshitij_Shankar_Resume.pdf` is already copied into `assets/` from the project folder so the **Download Resume** button works out of the box. Replace `assets/Kshitij_Shankar_Resume.pdf` anytime you update your resume.

## How to Run Locally

No server or installation is required. Double-click `index.html` to open it directly in Chrome, Edge, Firefox, or Safari.

## How to Deploy

### GitHub Pages
1. Create a new public repository on GitHub (for example, `portfolio` or `kshitijshankar.github.io`).
2. Push `index.html`, `css/`, `assets/`, and `README.md` to the `main` branch.
   ```bash
   git init
   git add index.html css assets README.md
   git commit -m "Add Data Analyst portfolio"
   git branch -M main
   git remote add origin https://github.com/kshitijshankar/<your-repo>.git
   git push -u origin main
   ```
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, then click **Save**.
5. After about a minute, your site will be live at `https://kshitijshankar.github.io/<your-repo>/` (or `https://kshitijshankar.github.io/` if named after your username).

### Netlify
1. Drag and drop the folder containing `index.html`, `css/`, and `assets/` onto [Netlify Drop](https://app.netlify.com/drop), or connect your GitHub repository.
2. Leave **Build command** blank and set **Publish directory** to `.` (root).

### Vercel
1. Import the GitHub repository in Vercel.
2. Select **Other** as the framework preset, leave **Build Command** empty, and set **Output Directory** to `.`.
3. Click **Deploy**.
