# Workshop website

A plain HTML and CSS site. It needs no build step and no dependencies.

```
index.html     ← all content (edit this)
style.css      ← colors and layout (change the variables at the top)
images/        ← speaker and organizer photos
.nojekyll      ← tells GitHub Pages to serve the files as they are
```

## Deploy on GitHub Pages

1. Create a repository on GitHub. Name it `<your-username>.github.io` for a root URL, or use any name to get `<your-username>.github.io/<repo>`.
2. Upload these files: drag and drop them on GitHub, or `git push` them.
3. In the repository, go to **Settings → Pages**. Under **Source**, choose **Deploy from a branch**, then select `main` and `/ (root)`, and click **Save**.
4. Your site is live within a minute or two. Every later commit redeploys it automatically.

For a custom domain such as `myworkshop.org`, enter it under **Settings → Pages → Custom domain**.

## Editing

- **Text:** sections in `index.html` are marked with `<!-- ===== SECTION ===== -->` comments.
- **Speakers and organizers:** copy a `<li class="card">…</li>` block. Cards show initials by default. To use a photo, put a square image (around 400×400 px) in `images/` and replace the `<span class="avatar">` with `<img src="images/name.jpg" alt="Portrait of Jane Doe" width="400" height="400">`.
- **Links on names:** wrap a name in a link, for example `<h3><a href="https://…">Jane Doe</a></h3>`.
- **Past deadlines:** add `class="passed"` to the date's `<li>`. The date then shows struck through.
- **Time slot:** once you know whether it's morning or afternoon, edit the date line in the top banner (marked `EDIT`).
- **Submission link:** replace "Submission details coming soon" with a button (marked `EDIT`).
- **Speakers and program:** replace the "Coming soon." lines with the snippets below.

### Snippet: speakers

Paste this in place of `<p class="coming-soon">Coming soon.</p>` in the Speakers section:

```html
<ul class="card-grid card-grid-wide" role="list">
  <li class="card">
    <span class="avatar" aria-hidden="true">JD</span>
    <h3><a href="https://example.org">Jane Doe</a></h3>
    <p>Professor, Some University</p>
    <p class="talk">Talk title</p>
  </li>
</ul>
```

### Snippet: program

Paste this in place of `<p class="coming-soon">Coming soon.</p>` in the Program section. Add `class="break"` to coffee break rows.

```html
<p>All times are Pacific Time (PST, UTC−8).</p>
<div class="table-wrap">
  <table>
    <caption class="visually-hidden">Workshop schedule</caption>
    <thead><tr><th scope="col">Time</th><th scope="col">Session</th></tr></thead>
    <tbody>
      <tr><td>09:00</td><td>Welcome and introductions</td></tr>
      <tr class="break"><td>11:00</td><td>Coffee break</td></tr>
    </tbody>
  </table>
</div>
```
- **Colors:** change `--accent` in `style.css`, for both the light and dark palettes. Check contrast at https://webaim.org/resources/contrastchecker/ and aim for at least 4.5:1.
- **Preview locally:** open `index.html` in a browser, or run `python3 -m http.server` in this folder.

## Accessibility built in

- Skip link and semantic landmarks (`header`, `nav`, `main`, `footer`)
- Visible keyboard focus, and accessible names on icon buttons
- Light and dark themes with readable contrast. The site follows the OS setting until a visitor uses the toggle.
- Respects `prefers-reduced-motion`
- A real `<table>` for the schedule, and `<time>` elements for dates
- Responsive down to small phones
