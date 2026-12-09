# AGENTS.md

This file provides guidance to AI coding agents working with code in this repository.

## What this is

The landing page for **Is That a Good Price (Cloud)** (ITAGP Cloud), an iOS/Android price logging app by g33kdev. It is a Jekyll static site built from Emil Baehr's "Automatic App Landing Page" GitHub Pages theme; `README.md` describes that template, not this site. GitHub Pages builds and deploys it on push. There is no build script, test suite or linter.

## Commands

Local preview (uses the `github-pages` gem, so the result matches the GitHub Pages build):

```sh
bundle install
bundle exec jekyll serve        # http://localhost:4000, output goes to _site/ (gitignored)
bundle exec jekyll build        # one-off build; use it to check for Liquid/Sass errors
docker compose up               # same dev server in the jekyll/jekyll image, gems cached in vendor/
```

## Architecture

- **`_config.yml` drives almost everything.** App info (`ios_app_id`, `play_app_id`, store links, name, price, description), the PostHog key, contact and social info, the `features` list, and all theme colors live here. The bottom section holds the Jekyll config: the `pages` collection is output at `/:path/`, and markdown is rendered with kramdown.
- **Colors flow from config into Sass.** `main.scss` has empty front matter so Jekyll runs Liquid on it. Liquid turns `site.*` config values into Sass variables, then the file imports the partials in `_sass/` (`base`, `layout`, `github-markdown`). To change a color, edit `_config.yml`, not the Sass.
- **Two layouts.** `index.html` uses `_layouts/default.html`, which renders the landing page: an iPhone preview, the app info, and the `features.html` and `footer.html` includes. Pages in `_pages/` use `_layouts/page.html`, which renders the markdown inside a `markdown-body` article.
- **`_includes/head.html` holds the SEO and sharing tags.** It adds app-link, Open Graph and Twitter card meta tags (from `ios_app_id`, `play_app_id`, `page_title`, `card_image`) and loads PostHog when `posthog_api_key` is set.
- **The iTunes lookup only fills blanks.** `_includes/appstoreimages.html` calls the iTunes lookup API at runtime with `ios_app_id` and fills in the icon, name, price and App Store link only where the matching `_config.yml` field is empty. This site sets all of them, so the config values win.
- **The device preview is picked from static files.** `_includes/screencontent.html` loops over `site.static_files`. It shows any image in `assets/screenshot/`, or, if `assets/videos/` holds a video file, it hides the screenshot and adds `<source>` tags (`.mp4`/`.mov` are added as video/mp4, plus `.ogg` and `.webm`). The device frame image is `assets/<device_color>.png`.
- **Header nav comes from page front matter.** `_includes/header.html` lists every page in `site.pages` with `include_in_header: true`, using its `title`, plus a "Press Kit" link if `presskit_download_link` is set.

## Content pages

- `_pages/changelog.md` is the "What's New" page at `/changelog/`. (The README calls this file `CHANGELOG.md`, but the real file is `_pages/changelog.md`.) Update it with the `update-changelog` skill in `.agents/skills/` (`.claude/skills` is a symlink to it). The skill adds `### **Version X.Y.Z**` entries under a `## Changelog` heading, newest first, from the `mobile_cloud-vX.Y.Z` tags in `g33kdev/itagp`.
- `_pages/privacypolicy.md` and `_pages/terms.md` are the privacy policy and terms. Both have `include_in_header: false`.
- Add a page by creating a new `.md` file in `_pages/` with `layout: page`, `title`, and `include_in_header`.
