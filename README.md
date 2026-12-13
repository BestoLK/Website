# Website

A simple, dependency-free static website, ready to publish with GitHub Pages.

## Stack

Plain HTML, CSS and vanilla JavaScript. No build step, no package manager.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page markup (hero, about, work, contact) |
| `styles.css` | Styling, responsive layout, dark/light theming |
| `script.js` | Footer year, mobile nav toggle, scroll reveal |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (no Jekyll) |
| `LICENSE` | Apache License 2.0 |

## Local preview

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Publish with GitHub Pages

1. Push this repository to GitHub on the `main` branch.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Wait for the first deployment to finish. The site will be available at:

```
https://bestolk.github.io/Website/
```

Every push to `main` republishes the site automatically.

## Customising

- Text and links: edit `index.html`.
- Colours and spacing: edit the custom properties in the `:root` block of `styles.css`.
- Add a page: copy `index.html`, rename it (for example `about.html`) and link it from the nav.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
