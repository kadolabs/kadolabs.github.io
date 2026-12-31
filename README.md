# kado labs

Portfolio of shipped projects.

Live at [https://kadolabs.github.io/](https://kadolabs.github.io/).

This is a static site: plain HTML and CSS at the repo root, no build step. GitHub Pages serves it from `main`.

## Add a project

1. Open `index.html`.
2. Find the `PROJECTS` comment and the `<ul class="project-grid">` list.
3. Copy the Jetset `<li class="project-card">` block (including its comments).
4. Paste the copy inside the same list, then edit:
   - the project name in `<h2>`
   - the one-line description in `<p>`
   - the status badge text (`Live`, or another short status)
   - the link button `href` and label
5. If the new project is the main thing people should know about, update the `<meta name="description">`, Open Graph, and Twitter description tags in the `<head>`.
6. Commit to `main`. GitHub Pages will publish the update.

Keep cards as siblings inside `.project-grid`. On wider screens they sit two-up; on a phone they stack.

## Local preview

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).
