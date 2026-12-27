---
layout: post
title: "Feature Test"
subtitle: "Testing the publication components and layout"
date: 2001-07-17
author: Admin
category: DEV
permalink: /dev/feature-test/
tags:
  - test
  - markdown
  - github
---

# Welcome to the test post!

This is a test publication for **The Underworld**.

The purpose of this post is to verify that all supported content elements render correctly.

*Collect. Document. Preserve.*

---

## 1. Text formatting

This paragraph tests **bold text**, *italic text*, and `inline code`.

You can also combine **bold and *italic* formatting**.

> This is a blockquote. It can be used for notes, important information or quotations.

<!-- Nota con título -->
{% include post-elements/note.html
  title="Good to know"
  text="This is an informational note for the reader."
%}

<!-- Nota sin título -->
{% include post-elements/note.html
  text="Remember to keep a backup before making changes."
%}

<!-- Nota para mostrar warnings -->
{% include post-elements/warning.html
  title="Important warning"
  text="Do not delete system files unless you understand their purpose."
%}

---

## 2. Lists

### Unordered list

- First item
- Second item
- Third item

### Ordered list

1. Open the repository.
2. Find the publication folder.
3. Edit the Markdown file.


## Expandable List

<details>
  <summary>Project files</summary>

  <ul>
    <li>index.html</li>
    <li>README.md</li>
    <li>assets/</li>
    <li>config.yml</li>
  </ul>
</details>

<details>
  <summary>Useful commands</summary>

  <ul>
    <li><code>git status</code></li>
    <li><code>git add .</code></li>
    <li><code>git commit</code></li>
  </ul>
</details>


## File Tree

{% capture project_tree %}
my-project/
├── assets/
│   ├── css/
│   │   └── style.css
│   └── images/
├── index.html
└── README.md
{% endcapture %}

{% include post-elements/tree.html title="Project structure" tree=project_tree %}



---

## 3. Tables

| Feature | Status | Notes |
|---|---|---|
| Markdown | Working | Basic formatting |
| Code blocks | Tested | Syntax highlighting |
| Images | Tested | Alt text and caption |
| Downloads | Tested | Sample file |

---

## 4. Code snippets

Example JavaScript code:

```javascript
function greet(name) {
  return `Hello, ${name}!`;
}

console.log(greet("Alicia"));
```

Inline code example: `console.log("Hello World");`


<!-- Code Block -->
{% capture example_code %}
function greet(name) {
  return `Hello, ${name}!`;
}

console.log(greet("Alicia"));
{% endcapture %}

{% include post-elements/code.html
  title="Greeting function"
  language="javascript"
  code=example_code
%}

---


## 5. Images

{% include post-elements/image.html
  src="/dev/feature-test/images/test-image.jpg"
  alt="A sample image for testing The Underworld"
  caption="Figure 1. Sample image used to test image rendering and captions."
%}

---

## 6. External links

Visit the [GitHub documentation](https://docs.github.com/).

This link should open the external documentation correctly.

---


## 7. Downloadable files

You can view the sample file below:

<a href="{{ '/dev/feature-test/downloads/sample.txt' | relative_url }}"
   target="_blank"
   rel="noopener noreferrer">
  View sample.txt
</a>

You can download the PDF template below:

<a href="{{ '/dev/feature-test/downloads/resume-template-mint.pdf' | relative_url }}"
   download="resume-template-mint.pdf">
  Download resume-template-mint.pdf
</a>

## Downloadable files with CSS

<!-- Abrir archivo TXT con CSS -->
{% include post-elements/download.html
  file="/dev/feature-test/downloads/sample.txt"
  name="View sample.txt"
  action="open"
%}

<!-- Descarga con CSS -->
{% include post-elements/download.html
  file="/dev/feature-test/downloads/resume-template-mint.pdf"
  name="Download resume template"
  action="download"
%}

---

## 8. Final notes

If everything looks correct, this publication confirms that the main Markdown elements are working.

**End of test publication.**

