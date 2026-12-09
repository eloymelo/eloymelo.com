---
title: "Adding images"
description: "Two ways to put a photo in a post, with or without a caption."
weight: 4
---

## Option A: a shared images folder (simplest)

1. Put the photo in `static/images/`, for example `static/images/bus-stop.jpg`.
2. In the post, write:

```markdown
![A bus stop at night with nobody waiting](/images/bus-stop.jpg)
```

The text in `[ ]` is the **alt text**: a description for people who can't see the image (blind readers, slow connections). Write what the picture shows in one short sentence.

## Option B: keep the photo next to the post

Make the post a folder instead of a single file:

```text
content/writing/the-bus-stop/
├── index.md        ← the post (what used to be the-bus-stop.md)
└── night.jpg
```

Then in `index.md`:

```markdown
![A bus stop at night](night.jpg)
```

This keeps everything for one post together. The URL stays the same: `/writing/the-bus-stop/`.

To create a post this way from the start:

```bash
hugo new content writing/the-bus-stop/index.md
```

## Image with a caption

```markdown
{{</* figure src="/images/bus-stop.jpg" alt="A bus stop at night" caption="Avenida Beira Mar, 11 p.m." */>}}
```

The caption appears in small text under the image.

## Tips

- **File names are case-sensitive on the live site.** `Photo.JPG` and `photo.jpg` are different files there, even if your Mac treats them as the same. Use lowercase names to avoid this.
- **Make photos smaller before adding them.** Phone photos are often 3–5 MB. Around 1600 pixels wide is plenty for this site. Smaller files make pages load faster and keep the repo small.
- **Check the photo for private information**, like faces of people who didn't agree to be online, house numbers or license plates.
