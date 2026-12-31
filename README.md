# dylanyuma.com

Source for my personal site and posts at [dylanyuma.com](https://dylanyuma.com), built with [Hugo](https://gohugo.io) and the [Bear Blog theme](https://github.com/janraasch/hugo-bearblog).

## Layout

| Path | What it is |
|---|---|
| `content/_index.md` | Home page and bio |
| `content/posts/_index.md` | Posts listing |
| `content/projects/<slug>.md` | One file per project or open source contribution. See [Adding a project](#adding-a-project) |
| `content/cv.md` | The cv tab, at `/cv/`. Shows `static/resume.pdf` inside the page |
| `content/other.md` | The Codeforces rating graph, at `/other/`. Not in the menu |
| `content/posts/<slug>/index.md` | One folder per published post, with its images alongside |
| `_drafts/` | Unpublished posts. Gitignored, so it stays on this machine, and outside `content/`, so it never renders |
| `hugo.toml` | Site config and menu |
| `themes/hugo-bearblog/` | The theme, as a git submodule. Don't edit it: a file at the same path in `layouts/` replaces the theme's |
| `layouts/` | What this site changes or adds: the Posts list, footer, styles, image captions, math, the feed and the Codeforces graph |
| `static/` | Files published as they are, including the response headers (`_headers`), redirects (`_redirects`) and files excluded from the Cloudflare Worker's assets (`.assetsignore`) |
| `archetypes/posts.md` | Starting front matter for a new post |

## Adding a project

Add a file to `content/projects/`:

```yaml
---
title: "my-project"
description: "What it does" # 60 characters at most, counting the title, or the build stops
date: 2026-10-19 # the first commit
link: https://github.com/ida314/my-project
---
```

The end date is the repo's latest commit, fetched from GitHub while the site builds. The site is rebuilt once a day to keep it current. Hugo caches GitHub's replies on this machine, so run `hugo --ignoreCache` to see new ones. Set `end` to give the date yourself, and `group: open-source` to list the entry under Open Source.

For a project with a page of its own instead of a link, leave out `link`, set `end` and `build: {render: always}`, and write the page below the front matter.

## Writing a post

Start drafts in `_drafts/`. The repo is public, so draft sources committed under `content/` are readable on GitHub even though the site hides them.

```sh
hugo new content --contentDir _drafts --kind posts my-slug/index.md
```

Move the folder into `content/posts/` when it's ready. Front matter looks like:

```yaml
---
title: "Post title"
description: "One line for search results and link previews"
images: [cover.jpg] # shown when someone shares the link
date: 2026-10-19
tags: [homelab] # only for the feed, not shown on the site
draft: true
---
```

Set `draft: false` and the date to the publish day when it's ready. Strip photo metadata before committing: `exiftool -all= -overwrite_original content/posts/<slug>/*.jpg`.

A few things differ from plain Markdown:

- `![Caption](photo.jpg)` on its own line shows the caption under the image. Put `{alt="What the photo shows"}` on the next line to describe it for screen readers. Large images are shrunk when the site builds.
- `$x^2$` and `$$x^2$$` are math, so write a dollar sign as `\$`.
- End a line with `\` to break it without starting a new paragraph.
- Raw HTML isn't allowed, and the deploy fails if a post has any.

## Previewing locally

Install Hugo with `sudo dnf install hugo`, and after a fresh clone run `git submodule update --init` to fetch the theme. Then:

```sh
hugo server -D # -D includes drafts in content/
```

## Deploying

Pushing to `main` runs `.github/workflows/publish.yml`, which builds the site and pushes the HTML to the `gh-pages` branch. A Cloudflare Worker serves `gh-pages` at dylanyuma.com. Keep `static/CNAME`: it makes the old GitHub Pages address redirect to dylanyuma.com. To force a redeploy without a content change:

```sh
git commit --allow-empty -m "Trigger redeploy" && git push
```

The workflow pins the Hugo version. When Fedora's Hugo moves ahead of it, update `hugo-version` to match, so the preview and the live site agree.

## Resume

The cv tab shows `static/resume.pdf`, a public version without a phone number or email. The deploy fails if any published PDF looks like it contains a phone number.

## License

Posts and images are CC BY 4.0; code is MIT. See [LICENSE.md](LICENSE.md).
