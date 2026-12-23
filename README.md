# barakinio.github.io

GitHub Pages builds this blog on every push to `main`.

To add a post, create `_posts/YYYY-MM-DD-short-name.md`. It appears at `/short-name/`.

```yaml
---
title: The title
description: One or two sentences. Shown on the home page and in link previews.
cover: /assets/short-name/chart.png     # optional, shown on the home page
cover_phone: /assets/short-name/chart-phone.png   # optional, a taller version for phones
image:
  path: /assets/short-name/card.png   # 1200 x 630
  width: 1200
  height: 630
  alt: What the picture shows
---
```

Preview locally with `bundle install` and `bundle exec jekyll serve`.
