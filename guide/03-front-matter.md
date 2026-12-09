---
title: "The settings at the top of a post"
description: "Title, date, draft, subtitle, tags, Portuguese."
weight: 3
---

Every post starts with a block like this, called the **front matter**:

```yaml
---
title: "The Man Who Waters the Sidewalk"
date: 2026-12-09T14:30:00-03:00
subtitle: "On habits that aren't about what they seem"
description: "A neighbour, a hose, and a sidewalk that is always wet."
tags: ["neighbourhood", "habits"]
portuguese: true
draft: false
---
```

## What each line does

| Setting | Required? | What it does |
|---|---|---|
| `title` | yes | The post's title. Keep the quotes around it. |
| `date` | yes | Publication date. Posts are sorted by it. |
| `draft` | yes | `true` = hidden from the live site. `false` = published. |
| `subtitle` | no | A line in italics under the title. |
| `description` | no | Short summary for Google and for link previews (WhatsApp, etc.). If you leave it out, the site uses the start of the post. |
| `tags` | no | Topics. Each tag gets its own page listing all its posts. |
| `portuguese` | no | `true` adds a "PT" label and tells browsers the post is in Portuguese. Leave it out for English posts. |
| `aliases` | no | Old URLs that should redirect to this post. |

To turn an optional setting off, delete the line or put `#` at the start of it.

## Things that can go wrong

- **A date in the future hides the post.** If the date is tomorrow, or even later today, the post won't appear until the site is rebuilt after that time. If a post doesn't show up, check the date first.
- **Titles with a colon (`:`) or quotes need care.** Always keep the title inside double quotes. If the title itself has double quotes, use single quotes outside:
  ```yaml
  title: 'The word "home"'
  ```
- **Tags:** use lowercase and keep reusing the same words (`city`, not sometimes `city` and sometimes `cities`). Otherwise you get two separate tag pages.
- **The two `---` lines** must stay exactly as they are, each on its own line.
