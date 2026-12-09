---
title: "Adding photos"
description: "Put a photo next to the post. The site resizes and cleans it for you."
weight: 4
---

## How it works

A post with a photo is a **folder** instead of a single file. The photo goes inside the folder, next to the text:

```text
content/blog/washing-the-bike/
├── index.md        ← the post
└── rain.jpg        ← the photo, straight from your phone
```

When the site is built, every photo used in the post is automatically:

1. **turned the right way up** (phones often save photos sideways with a note saying "rotate me"),
2. **made smaller**: 1600 pixels wide for computers, 800 for phones, so pages load fast,
3. **cleaned**: the hidden data inside the photo (phone model, date, **GPS location**) is removed from the published version.

The original file is never published. Only the cleaned, smaller copies are.

Posts without photos stay as single files (`content/blog/my-post.md`), exactly like before.

## Step by step

**1. Create the post as a folder:**

```bash
hugo new content blog/washing-the-bike/index.md
```

**2. Copy the photo into that folder:** `content/blog/washing-the-bike/rain.jpg`.

**3. Put it in the text** where you want it, on its own line:

```markdown
I spent the afternoon washing the bike, and then it started to rain.

![My motorcycle, wet, in front of the garage](rain.jpg)

Of course it did.
```

The text inside `[ ]` is the **alt text**: one short sentence saying what the photo shows. People who can't see the image (blind readers, slow connections) read or hear this instead.

**4. Optional caption under the photo:** add it in quotes after the file name:

```markdown
![My motorcycle, wet, in front of the garage](rain.jpg "Five minutes after I finished.")
```

## Several photos in one post

Same idea: put all of them in the folder and use each one where you want it.

```markdown
![First photo](one.jpg)

Some text.

![Second photo](two.jpg)
```

## Things to know

- **The original stays in your repo, and your repo is public.** The website only shows the cleaned copy, but anyone who browses your GitHub repo can download the original file, **including its GPS location**. To be safe, remove the location before adding a photo:
  - Most phones can turn off location for photos in the camera settings.
  - Or remove it on your computer with [exiftool](https://exiftool.org): `exiftool -gps:all= -overwrite_original rain.jpg`
- **Use JPG or PNG.** iPhones sometimes save photos as HEIC, which the site can't process. Export or share them as JPG first. On iPhone: Settings → Camera → Formats → Most Compatible.
- **Large photos make the repo grow.** The site resizes for visitors, but the original stays in Git forever. If a photo is very large (over 5 MB), make it smaller before adding it.
- **Lowercase file names** avoid surprises: the live site treats `Rain.JPG` and `rain.jpg` as different files.
- **Think about who is in the photo.** Faces of people who didn't agree to be online, house numbers and license plates are worth a second look.

## The old way still works

Photos in `static/images/` can still be used with `![text](/images/photo.jpg)`. But they are published **as they are**: not resized and not cleaned. The folder method above is better for photos from your phone.
