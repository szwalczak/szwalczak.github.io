# szymonwalczak.dev

The site of [Tolk](https://github.com/szwalczak/tolk), a language model built from scratch in Go,
and of its author, Szymon Walczak. One page of HTML and CSS written by hand: no generator, no
script, nothing loaded from elsewhere. GitHub Pages publishes it from `main`'s root; `CNAME` holds
the domain, and `.nojekyll` keeps Pages from running Jekyll.

`logo.png`, the wordmark, 463 × 128, and `icon.png`, the icon, 192 × 192, are made from their
originals in the code's `assets/` by `sips --resampleHeight 128` and `sips -z 192 192`.
