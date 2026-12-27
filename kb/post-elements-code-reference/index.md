---
layout: post
title: "Post Elements – Code Reference"
subtitle: "A practical guide to formatting posts in The Underworld."
date: 2026-12-27 00:00:00 -0600
author: Alicia
category: KB
tags:
- reference
- markdown
- liquid
- post-elements
permalink: /kb/post-elements-code-reference/
---


# Post Elements – Code Reference

A collection of reusable elements and formatting examples available in The Underworld.

Each section includes a visual example and its corresponding source code, ready to copy into new posts.

---

## 1. Notes

Use notes to display additional information or helpful explanations.

{% include post-elements/note.html title="Information" text="This is an informational note." %}

{% capture snippet %}
{% raw %}{% include post-elements/note.html
   title="Information"
   text="This is an informational note."
%}{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Usage" language="liquid" code=snippet %}

---

## 2. Warnings

Use warnings to highlight important information or potential problems.

{% include post-elements/warning.html title="Important" text="Be careful when modifying this configuration." %}

{% capture snippet %}
{% raw %}{% include post-elements/warning.html
   title="Important"
   text="Be careful when modifying this configuration."
%}{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Usage" language="liquid" code=snippet %}

---

## 3. Code snippets

Use code blocks to display source code with syntax highlighting and a copy button.

{% include post-elements/code.html title="JavaScript example" language="javascript" code="console.log('Hello, World!');" %}

{% capture snippet %}
{% raw %}{% include post-elements/code.html
   title="JavaScript example"
   language="javascript"
   code="console.log('Hello, World!');"
%}{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Usage" language="liquid" code=snippet %}

**Parameters:**

- `title`: Optional heading.
- `language`: Programming language.
- `code`: Source code to display.

---

## 4. Images

Use images to illustrate procedures, interfaces, or examples.

{% include post-elements/image.html
   src="/blogspot/dev/feature-test/images/test-image.jpg"
   alt="Example image"
   caption="Example image with caption."
%}

{% capture snippet %}
{% raw %}{% include post-elements/image.html
   src="/blogspot/dev/feature-test/images/test-image.jpg"
   alt="Example image"
   caption="Example image with caption."
%}{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Usage" language="liquid" code=snippet %}

**Parameters:**

- `src`: Image path.
- `alt`: Alternative description.
- `caption`: Optional caption.

---

## 5. Downloads and file links

Use file links to open files in a new tab or download them.

{% capture snippet %}
{% raw %}{% include post-elements/download.html
   file="assets/files/example.txt"
   name="Open text file"
%}{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Open in new tab" language="liquid" code=snippet %}

To force a download:

{% capture snippet %}
{% raw %}{% include post-elements/download.html
   file="assets/files/example.pdf"
   name="Download PDF"
   action="download"
%}{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Download file" language="liquid" code=snippet %}

**Parameters:**

- `file`: File path.
- `name`: Link text.
- `action`: Use `download` to download the file. Omit it to open the file in a new tab.

---

## 6. File trees

Use file trees to document project structures and directories.

{% capture tree_example %}
my-project/
├── assets/
│   ├── css/
│   │   └── style.css
│   └── images/
├── index.html
└── README.md
{% endcapture %}

{% include post-elements/tree.html title="Project structure" tree=tree_example %}

{% capture snippet %}
{% raw %}{% capture tree_example %}
my-project/
├── assets/
│   ├── css/
│   │   └── style.css
│   └── images/
├── index.html
└── README.md
{% endcapture %}

{% include post-elements/tree.html
   title="Project structure"
   tree=tree_example
%}{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Usage" language="liquid" code=snippet %}

---

## 7. Blockquotes

Use blockquotes for quotations, references, or highlighted information.

> This is a blockquote. It can be used for notes, references, or quoted information.

{% capture snippet %}
{% raw %}> This is a blockquote. It can be used for notes, references, or quoted information.{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Markdown" language="markdown" code=snippet %}

---

## 8. Lists

Markdown supports unordered and ordered lists.

**Unordered list:**

- First item
- Second item
- Third item

{% capture snippet %}
{% raw %}- First item
- Second item
- Third item{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Unordered list" language="markdown" code=snippet %}

**Ordered list:**

1. First step
2. Second step
3. Third step

{% capture snippet %}
{% raw %}1. First step
2. Second step
3. Third step{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Ordered list" language="markdown" code=snippet %}

---

## 9. Expandable sections

Use HTML `<details>` and `<summary>` to create expandable content.

<details>
  <summary>Project files</summary>

  - index.html
  - README.md
  - assets/
  - config.yml
</details>

{% capture snippet %}
{% raw %}<details>
  <summary>Project files</summary>

  - index.html
  - README.md
  - assets/
  - config.yml
</details>{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Usage" language="html" code=snippet %}

To keep a section open by default, add the `open` attribute:

{% capture snippet %}
{% raw %}<details open>
  <summary>Project files</summary>
  Content goes here.
</details>{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Open by default" language="html" code=snippet %}

---

## 10. Tables

Markdown tables are supported natively.

| Element | Purpose |
|---|---|
| Note | Additional information |
| Warning | Important alerts |
| Code | Source code |
| Image | Visual content |

{% capture snippet %}
{% raw %}| Element | Purpose |
|---|---|
| Note | Additional information |
| Warning | Important alerts |
| Code | Source code |
| Image | Visual content |{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Markdown table" language="markdown" code=snippet %}

---

## 11. Horizontal rules

Use horizontal rules to separate sections.

---

{% capture snippet %}
{% raw %}---{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Markdown" language="markdown" code=snippet %}

---

## 12. Text formatting

Markdown supports several text styles.

| Style | Example |
|---|---|
| Bold | **Bold text** |
| Italic | *Italic text* |
| Bold and italic | ***Bold and italic*** |
| Inline code | `git status` |
| Strikethrough | ~~Removed text~~ |

{% capture snippet %}
{% raw %}**Bold text**

*Italic text*

***Bold and italic***

`git status`

~~Removed text~~{% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Markdown formatting" language="markdown" code=snippet %}

---

## 13. Links

Use Markdown links to reference websites or other resources.

[Visit GitHub](https://github.com/)

{% capture snippet %}
{% raw %}[Visit GitHub](https://github.com/){% endraw %}
{% endcapture %}
{% include post-elements/code.html title="Markdown link" language="markdown" code=snippet %}

---

**Reference complete.**

Collect. Document. Preserve.
