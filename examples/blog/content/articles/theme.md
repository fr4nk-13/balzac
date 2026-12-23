---
template: "article.html"
title: "The theme of this site"
description: "What the templates, the stylesheet and the scripts of this site add to your pages."
order: 6
tags: [article, templates, theme]
---

balzac has no theme of its own: it only runs your templates. This site,
which is `examples/blog` in the sources, comes with templates, a
stylesheet and two small scripts that you can copy as a starting point.
[balzac-starter](https://github.com/fr4nk-13/balzac-starter) is a site
with this theme, ready to be used.

This page shows what they give you.

## Light and dark

The button at the right of the menu switches between the dark and the
light colours. Dark is the default, and the choice is remembered by the
browser.

## Table of contents

On a wide screen, an article shows an "On this page" list next to its
text. `toc.js` builds it from the `##` and `###` headings, and marks the
one you are reading. It stays hidden when a page has fewer than two
headings.

Each heading also shows a mark when you point at it: a link to that
heading, ready to be copied.

## Code blocks

A code block shows the name of its language, and is coloured by
[highlight.js](https://highlightjs.org/):

```ocaml
let ( let* ) = Option.bind

let ratio a b =
  let* x = int_of_string_opt a in
  let* y = int_of_string_opt b in
  if y = 0 then None else Some (x / y)
```

highlight.js is loaded from a CDN in `templates/base.html`. Its main file
knows the most common languages, such as Bash, HTML, YAML, Python or
Rust. Any other language needs one more `<script>` line, which is how
OCaml is added on this site.

<div class="callout orange">

**Careful.** Without a network, or without JavaScript, the code is still
shown, in one colour.

</div>

## Callouts

A callout is a block that stands out from the text. There are four
colours:

<div class="callout blue">

**Blue.** For a definition or a piece of information.

</div>

<div class="callout green">

**Green.** For a tip, or something to remember.

</div>

<div class="callout orange">

**Orange.** For something to be careful about.

</div>

<div class="callout red">

**Red.** For a pitfall or an error.

</div>

A callout is a `<div>` written in the Markdown file. The empty lines
around its content are required, so that the Markdown inside is
converted:

```markdown
<div class="callout red">

**Red.** For a pitfall or an *error*.

</div>
```

The colours are `red`, `orange`, `green` and `blue`.

<div class="callout">

Without a colour, a callout takes the one of the theme.

</div>

## Quotes

A Markdown quote is shown as a note:

> Put quotes around dates in the front matter.

## Tables

| Law            | Equality                                             |
| -------------- | ---------------------------------------------------- |
| Left identity  | `bind (return x) f = f x`                            |
| Right identity | `bind m return = m`                                  |
| Associativity  | `bind (bind m f) g = bind m (fun x -> bind (f x) g)` |

On a narrow screen, a table that is too wide scrolls sideways instead of
breaking the page.
