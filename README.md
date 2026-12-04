# Technology Shelf

Personal knowledge base of technologies, tools and skills, published with GitHub Pages
(Just the Docs theme): https://petarstoykov.github.io/technology-shelf/

## Adding a page

1. Create `<category>/<topic>.md` with front-matter:
   ```yaml
   ---
   title: Topic
   parent: Category
   ---
   ```
2. Each category folder has an `index.md` with `has_children: true`.
3. Use `_templates/entry.md` as a starting point for entries.
4. Learning entries carry a status label under their heading: `In progress` or `Completed`.

Old content is in [`archive/`](./archive/).

## Preview locally

```bash
gem install bundler jekyll jekyll-remote-theme just-the-docs
jekyll serve
```
