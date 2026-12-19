# Jinghao Liu — Academic Homepage

Personal academic homepage hosted on GitHub Pages at [jasonhistoria.github.io](https://jasonhistoria.github.io/).

Built as a single dependency-free HTML file (`index.html`) with static assets in `assets/` — no Jekyll, Ruby, or Node build pipeline required.

## Structure

```text
index.html
.nojekyll
assets/
  img/
    prof_pic.jpg
    favicon.png
    og_image.jpg
    publication_preview/
      flex_pi.jpg
  pdf/
    cv.pdf
```

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
