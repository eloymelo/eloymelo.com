# eloymelo.com

My personal site, built with [Hugo](https://gohugo.io). No theme to install: the design lives in `layouts/` and `assets/css/main.css`.

## Private writing guide

The `guide/` folder holds a how-to guide for writing on this site. It only appears when you run `hugo server` (as **Guide** in the menu). Cloudflare runs plain `hugo`, which never builds it. The setting that makes this work is in `config/development/hugo.toml`.

## Sections

| Folder              | URL                | What goes there                             |
|---------------------|--------------------|---------------------------------------------|
| `content/writing/`  | `/writing/`        | Essays and notes about everyday life        |
| `content/book/`     | `/book/`           | Ideas, excerpts and notes from my book      |
| `content/tech/posts/`     | `/tech/posts/`     | Tech write-ups                        |
| `content/tech/tutorials/` | `/tech/tutorials/` | Step-by-step guides                   |
| `content/tech/projects/`  | `/tech/projects/`  | Things I've built                     |

Writing and Book posts appear on the home page and in the RSS feed. Tech posts appear in their own section, with the 3 latest also shown on the home page.

## Writing a new post

```bash
hugo new content writing/the-bus-stop.md      # an essay
hugo new content book/chapter-one-excerpt.md  # something from the book
hugo new content tech/posts/my-new-setup.md   # a tech post
```

The file name becomes the URL, so use lowercase words joined by dashes.

Every new post starts as a **draft** (`draft: true`), which means it is not published. To publish, change it to `draft: false`.

### Preview on your computer

```bash
hugo server -D
```

Open http://localhost:1313. The `-D` flag also shows drafts.

### Optional fields at the top of a post

```yaml
subtitle: "A short line under the title"
description: "Summary used by search engines and link previews"
portuguese: true    # marks the post as Portuguese (adds a PT label)
tags: ["walking", "city"]
```

### Formatting cheat sheet

```markdown
*italic*   **bold**   [a link](https://example.com)

> A quote

---            (a line of three dashes = scene break)

![Description of the image](/images/photo.jpg)
```

Put images in `static/images/`.

## From LibreOffice to the site

To share a piece of the book: copy the text from LibreOffice Writer and paste it into a new file in `content/book/`. Paragraphs need an empty line between them. Italics need to be re-added with `*asterisks*`.

## Old links

All old URLs (`/posts/...`, `/tutorials/...`, `/projects/...`) still work. They redirect to their new place under `/tech/` through the `aliases` field in each file. The PowerShell script URL (`/scripts/win/setup.ps1`) did not change.

## Fonts

Body text uses [Literata](https://github.com/googlefonts/literata) (SIL Open Font License), self-hosted in `static/fonts/`.
