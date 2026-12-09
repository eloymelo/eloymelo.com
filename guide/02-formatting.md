---
title: "Formatting cheat sheet"
description: "Italics, scene breaks, quotes, dashes, footnotes, poems and more."
weight: 2
toc: true
---

Posts are written in **Markdown**: plain text with a few symbols for formatting. Each section below shows what you type, then how it looks.

## Paragraphs

Leave an **empty line** between paragraphs. A single line break is ignored: the two lines get joined into one paragraph.

```markdown
This is the first paragraph.

This is the second one.
```

## Italic and bold

```markdown
*italic*   **bold**   ***bold and italic***   ~~crossed out~~
```

<div class="example">

*italic* · **bold** · ***bold and italic*** · ~~crossed out~~

</div>

There can't be a space right after the opening `*` or before the closing one. `* word*` won't work.

## Scene break

To mark a pause or a change of scene, put three asterisks on a line by themselves, with an empty line above and below:

```markdown
...and that was the last time I saw him.

***

Two years later, the bakery closed.
```

<div class="example">

...and that was the last time I saw him.

***

Two years later, the bakery closed.

</div>

`---` does the same thing, but **only if there is an empty line above it**. Without the empty line, `---` turns the line above it into a heading. That's why `***` is safer.

## Headings inside a post

The post title is already the biggest heading. Inside the post, use `##` for sections and `###` for smaller ones:

```markdown
## Part one
### A smaller section
```

Most short essays don't need headings at all.

## Quotes

```markdown
> Some habits are not for the thing they touch.
```

<div class="example">

> Some habits are not for the thing they touch.

</div>

## Dashes, quotes and "..."

The site fixes punctuation for you when it builds:

| You type   | You get |
|------------|---------|
| `--`       | – (en dash) |
| `---` inside a sentence | — (em dash) |
| `...`      | … |
| `"text"`   | “text” (curly quotes) |
| `it's`     | it’s |

So `He waited --- and waited.` becomes: He waited --- and waited.

You can also type the real characters (— “ ” …) directly. Both work.

## Line breaks without a new paragraph (poems, lists of lines)

End the line with a backslash `\`:

```markdown
I walked to the corner,\
the corner walked away,\
and the bus never came.
```

<div class="example">

I walked to the corner,\
the corner walked away,\
and the bus never came.

</div>

## Links

```markdown
[a link to another site](https://example.com)
[a link to one of my posts](/writing/the-bus-stop/)
```

For links to your own posts, start with `/` and leave out `eloymelo.com`. That way they also work in the local preview.

## Footnotes

```markdown
I counted forty-two people in the queue.[^1]

[^1]: Forty-three, if you count the dog.
```

<div class="example">

I counted forty-two people in the queue.[^1]

[^1]: Forty-three, if you count the dog.

</div>

The note goes to the bottom of the post automatically, with a link back.

## Lists

```markdown
- one thing
- another thing

1. first
2. second
```

## Showing a symbol literally

If you want a real `*` (or `_`, `#`, `[`) in your text without it turning into formatting, put a backslash before it: `\*`.

## Notes to yourself

```markdown
<!-- TODO: find a better ending -->
```

This hides the note on the page, but it **is still in the page's HTML source** on the live site. Anyone who views the source can read it. Delete these notes before publishing.
