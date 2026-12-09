---
title: "Publishing a post, step by step"
description: "From an empty file to a live post."
weight: 1
---

## 1. Create the file

Open a terminal in `~/projects/eloymelo.com` and run one of these:

```bash
hugo new content blog/the-bus-stop.md       # a blog post
hugo new content books/chapter-one-excerpt.md   # something from a book
hugo new content tech/posts/my-new-setup.md    # a tech post
```

- The **file name becomes the URL**: `blog/the-bus-stop.md` becomes `eloymelo.com/blog/the-bus-stop/`.
- Use lowercase words joined by dashes. No spaces, no accents (`fila-do-pao.md`, not `fila do pão.md`).
- The title is made from the file name. You can change it inside the file.
- **Post with photos?** Create it as a folder instead: `hugo new content blog/washing-the-bike/index.md`. See "Adding photos".

## 2. Write

Open the file in any text editor. The part between the two `---` lines at the top is the **front matter** (the post's settings). Write your text below the second `---`.

## 3. Preview

```bash
hugo server -D
```

Open <http://localhost:1313>. The page reloads by itself every time you save the file. `-D` shows drafts too. Stop the server with `Ctrl+C`.

## 4. Publish

In the front matter, change:

```yaml
draft: true
```

to:

```yaml
draft: false
```

Then send it to GitHub:

```bash
git add -A
git commit -m "New post: The bus stop"
git push
```

Cloudflare builds the site after every push to `main`. It usually takes a minute or two.

## 5. Check the live site

Open the post on eloymelo.com. If you still see an old version, hard-refresh: `Ctrl+Shift+R` (or `Cmd+Shift+R` on a Mac).

## Editing a post after it's published

Edit the file, save, then `git add -A`, `git commit`, `git push` again. Same as above.

## Removing a post

- To hide it: set `draft: true` again and push.
- To delete it: delete the file and push.

## Changing the URL of a published post

If you rename the file, the old link stops working. To keep old links working, add the old address to the front matter:

```yaml
aliases: ["/blog/old-name/"]
```
