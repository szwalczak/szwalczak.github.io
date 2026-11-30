# szymonwalczak.dev

The site of Szymon Walczak and of [Tolk](https://github.com/szwalczak/tolk), a language model
built from scratch in Go. HTML and CSS written by hand: no generator, no script, nothing loaded
from elsewhere. GitHub Pages publishes it from `main`'s root; `CNAME` holds the domain, and
`.nojekyll` keeps Pages from running Jekyll.

- `index.html`: the author's page.
- `tolk/index.html`: Tolk's page.
- `style.css`: the one stylesheet of both, in the studio's look.

The pictures:

- `logo.png`, the wordmark, 463 × 128, and `icon.png`, the icon, 192 × 192, are made from their
  originals in the code's `assets/` by `sips --resampleHeight 128` and `sips -z 192 192`.
- `tolk/studio.png` is the studio after phase 7's GPT preset, trained on the GPU: a screenshot by
  headless Chrome at 1440 × 1045 and a scale of 2, made 2000 wide by `sips -Z 2000`. The code's
  `assets/studio.png` is the same file, for its README.
- `tolk/preview.png` is the social preview, 1280 × 640: the wordmark, one line and the links,
  rendered by headless Chrome. GitHub shows it for the repository (uploaded in its settings by
  hand, since GitHub has no API for it); the pages name it as `og:image`.
- `tolk/llms-in-go.jpg` is the book's cover in Leanpub's 2:3, from the book's
  `cover/llms-in-go-leanpub.png` by `sips -Z 600` and `sips -s format jpeg -s formatOptions 82`.
