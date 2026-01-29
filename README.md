# Resume – Single-Page HTML

A single-page resume built with plain HTML (no CSS or JavaScript). The page uses semantic structure—headings, sections, lists, and tables—so it’s easy to read and works well in any browser or when printed.

---

## What’s in the repo

- **content.html** – The resume page. Open it in a browser to view.
- **README.md** – This file (setup, usage, and screenshots).

---

## Setup

No build step or server is required. You only need the HTML file and a browser.

1. Clone or download the repo.
2. Open `content.html` in your browser (double-click the file or drag it into the browser window).

**Optional:** To avoid file-protocol issues (e.g. with some links), run a simple local server from the project folder:

```bash
# Python 3
python -m http.server 8000

# Then visit http://localhost:8000/content.html
```

---

## Usage

- **View:** Open `content.html` in Chrome, Firefox, Edge, or any modern browser.
- **Print / PDF:** Use the browser’s Print option (Ctrl+P / Cmd+P) and choose “Save as PDF” if you want a PDF.
- **Edit:** Change text, links, or structure directly in `content.html` with any text editor.

Update the LinkedIn and Github links in the file with your real profile URLs before sharing or deploying.

---

## Layout and structure

The page is organized so that:

- **Headings** (`<h1>`, `<h2>`, `<h3>`) define sections (name, About, Experience, Skills, Projects, Education, Contact).
- **Horizontal rules** (`<hr>`) separate sections for clarity.
- **Tables** are used for Experience (Position, Company, Duration) and Education (Degree, Institution, Year).
- **Lists** (`<ul>`, `<li>`) are used for role highlights, skills, and project details.
- **Paragraphs** (`<p>`) and **links** (`<a>`) are used for contact info and profile links.

No CSS is used; spacing and alignment come from default browser styling so the layout stays consistent and readable.

---

## Demo

- **Live link:** _(Add your deployed URL here if you host the page on GitHub Pages, Netlify, etc.)_

---

## Repository

This repo is public so evaluators can open it and run the setup steps above. If you have any questions or run into issues, open an issue in the repo.
