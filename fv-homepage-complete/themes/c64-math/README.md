# C64 Math — Hugo theme

Custom theme with C64 colours, lattice graphic, responsive layout, persistent C64/paper reading modes, accessible navigation and optional KaTeX. No external fonts or tracking. KaTeX is loaded from jsDelivr when math is enabled; vendor those assets locally if you want no external requests. Use `$...$` or `$$...$$` for mathematics. For formulas with Markdown-sensitive characters, Hugo may need passthrough rendering (see below).

## Install in your existing site (macOS)

Unzip the archive in Downloads. From Terminal:

```sh
cd ~/Projects/frankvallentin.github.io
mkdir -p themes
cp -R ~/Downloads/c64-math themes/
cp hugo.toml hugo.toml.backup
cp themes/c64-math/exampleSite/hugo.toml hugo.toml
```

This changes your configuration, not existing content. To install sample content without overwriting existing files:

```sh
cp -Rn themes/c64-math/exampleSite/content/. content/
hugo server -D
```

Visit http://localhost:1313. Existing PaperMod files can stay in place; the new config selects c64-math. If you have custom project-level layouts, these may override the theme. Review the sample pages and menu links before publishing; remove placeholder content or replace it. The sample configuration replaces earlier menu/settings; merge your backup if needed. If the theme is tracked as ordinary files, no submodule is needed.

For current Hugo versions, enable Goldmark passthrough for robust math:

```toml
[markup.goldmark.extensions.passthrough]
enable = true
[markup.goldmark.extensions.passthrough.delimiters]
inline = [['$', '$']]
block = [['$$', '$$']]
```

## Publish

If your GitHub Pages Hugo Actions workflow is already configured, stop the preview with Ctrl+C, then run `hugo`, `git status`, `git add hugo.toml content themes/c64-math`, `git commit -m "Add C64 academic theme"`, and `git push`. Do not commit the backup configuration unless desired. Otherwise configure GitHub Pages to use GitHub Actions following https://gohugo.io/host-and-deploy/deploy-to-github-pages/.

## Customize

Edit `hugo.toml`, `content/_index.md`, and `themes/c64-math/static/css/c64.css`. The theme uses system monospace rather than a proprietary Commodore font. Modern and legacy template paths are included for Hugo compatibility; if changing templates, keep corresponding copies synchronized. The sample homepage is written for a root-hosted user site.
