# davidmartuscello.github.io

Personal website of David Martuscello, video creator: https://davidmartuscello.github.io

Built with [Hugo](https://gohugo.io/) using the [brewm theme](https://github.com/foxihd/hugo-brewm)
(a git submodule in `themes/brewm`; clone with `--recurse-submodules`).

- Homepage bio (left panel): `content/bio.md`
- Homepage featured projects: `content/_index.md`
- Music videos: `content/music-videos.md`
- Podcasts: `content/podcasts.md`
- Fanedits: `content/fanedits.md`
- Connect page (email and links): `content/connect.md`
- Footer: `content/footer.md`
- Style tweaks: `assets/css/custom.css`

Run locally:

```
hugo serve
```

Pushing to `main` builds the site and deploys it to the `gh-pages` branch via
`.github/workflows/github-pages.yml`.
