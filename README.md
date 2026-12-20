# jjnicolas.github.io

Landing page for my Mac, iPhone and iPad apps and developer tools, published with GitHub Pages
at **https://apps.tnfnet.org**.

It's a static site: plain `index.html` + `style.css`, no build step. To add a new app:

1. Copy an `<article class="card">` block into the right section of `index.html` and update the
   icon, name, description, tags, requirements and links. Featured cards also need a 600 × 900
   screenshot in `screenshots/`.
2. Add it to the JSON-LD list in the `<head>`, and update `position` and `numberOfItems`.

Keep the card ids: Observe's App Store listing links to `#observe`.

## License

MIT © Julien Nicolas. This covers the website, not the apps.
