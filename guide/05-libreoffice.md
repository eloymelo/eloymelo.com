---
title: "From LibreOffice to the site"
description: "Getting text from your book file into a post without losing italics."
weight: 5
---

## For a short piece: copy and paste

1. Copy the text from LibreOffice Writer.
2. Paste it into the post file, below the front matter.
3. Make sure there is an **empty line between paragraphs**. Pasted text sometimes has only one line break, and the site would join those paragraphs together.
4. **Italics and bold are lost** when you paste. Add them back with `*italic*` and `**bold**`.

## For a long piece: convert with pandoc

[pandoc](https://pandoc.org) is a free tool that converts documents. It keeps italics, bold, headings and lists.

**Install it once:**

```bash
brew install pandoc          # macOS
sudo dnf install pandoc      # Fedora
sudo apt install pandoc      # Debian
```

**Convert:**

```bash
pandoc chapter-one.odt -t commonmark --wrap=none -o chapter-one.md
```

- `chapter-one.odt` is your LibreOffice file.
- `-t commonmark` produces the kind of Markdown this site uses.
- `--wrap=none` keeps each paragraph on one line, which is easier to edit.

Then open `chapter-one.md`, copy the part you want to share, and paste it into a new post in `content/books/`.

**Check after converting:**

- Scene breaks in your document may come out as something odd, or disappear. Replace them with `***`.
- Text formatted as underlined or in colours can come out with extra symbols. Delete them.
- Page numbers, headers and footers are left out, which is what you want.

## Keep LibreOffice as the master copy

The book lives in LibreOffice. The site only gets copies of pieces of it. If you change a passage after posting it, decide whether to update the post too. Otherwise the two versions will drift apart. That's fine, just make it a choice.
