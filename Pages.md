
## Pages

All `*.md` files found under `--docdir` are parsed as Markdown
and added to the Pages menu.

(The default `--docdir` is `./markdowns`, following compliance-masonry
conventions.)

### Front-matter metadata

Markdown files may include YAML metadata at the beginning of the file,
delimited by lines consisting of three dashes:

```
---
title: ...
date: ...
author: ...
version: ...
---
```
Recognized fields include `title`, `date`, `author`, and `version`.
`title` is the page title; the others will be displayed
in the page identification section.

### Markdown flavor

Currently uses `markdown-it` default options, namely
CommonMark + GFM Tables and Strikethrough.

Will probably add footnotes and wikilinks.

### Cross-references

Pages are identified by their pathname relative to `--docdir`,
including the `.md` extension.

### Heading levels

The default page template uses H1 for the page title.
Page contents should generally use H2 and above.

## Rendering

The following data is available to the template system:

- `page.html` - HTML rendering of page contents
- `page.data` - frontmattter metadata

## Future Plans

The intent is to incorporate Pages into [[Documents]].

### Pages as Components

*(TBD)* Basic idea: if frontmatter contains fields: 

- component:
- implementation_status: 
- satisfies: ...

generate a Component record. Rationale: keep Component
metadata in sync with component documentation.

