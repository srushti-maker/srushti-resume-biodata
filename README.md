# Srushti Pujari: Resume and Bio-data Website
A nine-page static personal website for Programming Assignment 1.

**Features:** responsive menu, jQuery animations, form validation, printable resume and bio-data, PDF downloads.
**Technologies:** HTML5, CSS3, JavaScript, jQuery 3.7.1 (CDN, needs internet).
**Folders:** nine `.html` pages, `css/`, `js/`, `assets/images/`, `documents/`.

## Run locally
Unzip, open the folder in VS Code, install Live Server, right-click `index.html` > Open with Live Server.

## Host on GitHub Pages
1. Create a public repository named `srushti-resume-website`.
2. Click "uploading an existing file", drag in everything inside the folder, and commit.
3. Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save.
4. Wait a few minutes, then open the link shown there. It depends on your username and repository name.

## Update
Edit the files and upload them again. To replace the photo or PDFs, keep the same file names in `assets/images/` and `documents/`. Page text is separate from the PDFs, so update both.

## For your viva
- **HTML:** header, nav, main, section, article, footer, table, form, lists, links.
- **CSS:** variables, Flexbox (stacked cards, hero), media queries, transitions, `@media print`, `@page`.
- **JavaScript:** `Date`, regular expression for email, `window.print()`, `preventDefault()`.
- **jQuery:** `on`, `animate`, `fadeIn`, `fadeOut`, `fadeToggle`, `slideToggle`, `hover`.
- **Pages:** connected by relative `<a href>` links in the same navigation bar.
- **Printing:** print CSS hides navigation and buttons; long content flows onto more pages.
- **Hosting:** GitHub Pages serves the static files; there is no backend.
