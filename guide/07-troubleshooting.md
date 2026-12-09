---
title: "When something goes wrong"
description: "Common problems and what to check first."
weight: 7
---

## The post doesn't show up

Check these in order:

1. **Is it still a draft?** `draft: true` posts only show with `hugo server -D`, never on the live site.
2. **Is the date in the future?** Future-dated posts are hidden. Fix the date, or wait for a rebuild after that time.
3. **Is it in the right folder?** Only `content/blog/` and `content/books/` appear on the home page. Tech posts go under "Tech".
4. **Is the front matter broken?** Look at the terminal where `hugo server` is running. If there's an error, it usually names the file and the line. Common causes: a missing quote in the title, or one of the two `---` lines missing.

## It works on my computer but not on the live site

1. **Did you push?** Run `git status`. If it lists your file, it wasn't committed. Run `git add -A`, `git commit -m "..."`, `git push`.
2. **Did the Cloudflare build fail?** Check Cloudflare → Workers & Pages → your project → Deployments. Open the failed one and read the log.
3. **Is the browser showing an old copy?** Hard-refresh with `Ctrl+Shift+R` (or `Cmd+Shift+R`).

## Paragraphs are stuck together

You need an **empty line** between paragraphs. One line break isn't enough.

## Asterisks show up instead of italics

- There's a space just inside the asterisks: `* word*` should be `*word*`.
- Or the asterisks don't match: one opening `*`, two closing `**`.

## A line of text became a big heading

You put `---` directly under a line of text. Add an empty line above `---`, or use `***` for scene breaks.

## The photo doesn't appear

1. **Is the post a folder?** For `![...](rain.jpg)` to work, the post must be `content/blog/my-post/index.md` with `rain.jpg` in the same folder.
2. **Check the file name, including upper/lower case.** `Rain.JPG` is not `rain.jpg`.
3. **Is it a HEIC file?** The site can only process JPG, PNG and WebP. Convert it to JPG.
4. **Did you commit the photo?** `git add -A` includes it. Check `git status`.

## Git says something scary

Don't run commands you don't understand to make an error go away, especially ones with `--force` or `reset --hard`. Copy the full message and ask for help first. Almost everything in Git can be undone, as long as you don't force it.
