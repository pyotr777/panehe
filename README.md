# Panehe

Panehe is a minimal static site generator (SSG) for people who know HTML and Python and don't want to learn anything else. Pages are plain HTML with embedded Python: no template language, no config file, and only one dependency (BeautifulSoup). It works well with AI assistants, which already know both languages.

The source directory is easy to understand because it mirrors the built site: every page sits at the same path it will have in the output. The only addition is an optional `_include/` folder for headers, footers and other shared parts.

For every `.html` file, Panehe runs each `<script type="text/python">` block and replaces it with whatever the block prints. The only Panehe-specific function is `include()`, which renders another file and inserts its output. All other files (CSS, images, and so on) are copied unchanged.

## Install

```
pip install -r requirements.txt
```

Needs Python 3.9+ and BeautifulSoup 4, nothing else.

## Usage

```
python panehe.py <source-dir> -o <output-dir>
```

See [`demosite/`](demosite/) for a small worked example, or run it directly:

```
python panehe.py demosite/rawsite -o demosite/site
```

## How it works

Inside any `.html` file, a block with Python code like this is executed at build time and replaced with whatever it prints:

```html
<script type="text/python">
print("Hello, world")
</script>
```

Inserts can call `include(filename, **params)` to render another file and splice in its output:

```html
<script type="text/python">
html, soup = include("_include/header.html", title="My page")
print(html)
</script>
```

`filename` is resolved relative to the file calling `include()`, not to the site root. `include()` returns both the rendered HTML string and a [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/) parse of it, so a page can extract structured data (a title, a heading, a list of links) from a file it includes, not just its raw text:

```html
<script type="text/python">
html, soup = include("posts/hello-world/index.html")
print(f"<a href='posts/hello-world/index.html'>{soup.title.string}</a>")
</script>
```

### `_include` directory

A directory named `_include/` is never copied to the output — it's meant for templates and shared code that only exist to be included, such as headers and footers (see demosite for an example).

### Namespace

Every insert `<script type="text/python"></script>`  in a file shares one namespace. It always has:

* `soup`

A read-only BeautifulSoup view of the file's own source — parsed from this file's original text, before any of its own inserts have run.

```python
print(f"<title>{soup.title.string}</title>")
```

* `include(filename, **params)`

Renders another file and splices in its output, as shown above.

* `params`

The parameters this file was included with. Available two ways at once: as a plain variable, and inside `params`.

```html
<script type="text/python">
# this file was included as include("card.html", title="Hello")
print(title)            # "Hello"
print(params.get("title", "default title"))  # also "Hello"
</script>
```

* `__file__`

This file's own path.

```python
import os
print(f"<!-- rendered from {os.path.basename(__file__)} -->")
```

* `page_file`

The path of the top-level page currently being built — the same value across every template it includes, however deeply nested.

```python
import os
print(f"<!-- part of building {os.path.basename(page_file)} -->")
```

**Reserved names:** `soup, include, params, __file__, page_file`. Using one as an `include()` parameter raises a `ValueError`.

### A note on trust

Inserts run as plain, unsandboxed Python. Building a site with Panehe means executing whatever code is in its `.html` files. **Only use with a `rawsite` you trust.**


## Philosophy

The main principle of this tool is *ease of use*. Three rules this tool tries not to break:

1. **It is easy to start — nothing new to learn.** Only HTML and Python (CSS and JavaScript to your liking) — languages you already know, not a dialect invented for this tool. There is no shortcode syntax, no template language, no component model, no tag library to memorise.
2. **The site is easy to maintain — nothing to install or configure.** One script, one dependency. No config file, no themes, no plugin system, no build cache. 
3. **The code is easy to understand — no transformation, no intermediate format.** What you write is what ends up in the browser. There's no Markdown-to-HTML step, no special character escapes or substitutions, no compiled template layer standing between your source and the result — reading the source tells you what the page does.

Together, these rules pick a different trade-off than Hugo, Jekyll, Eleventy, or Astro do. Each of those tools is more capable — asset pipelines, incremental builds, huge theme ecosystems — but that capability comes bundled with a templating language of its own to learn (Go templates, Liquid, Nunjucks or one of a dozen other engines, JSX-like components) and a translation step from the template language into HTML. Most of them also come with a toolchain to install and maintain — Ruby and gems for Jekyll, Node and npm for Eleventy and Astro. Hugo ships as a single self-contained binary, but it still asks you to learn Go templates before you can use it. This tool isn't trying to compete on features; it exists for the case where you don't need any of those features, and the fastest way to build a website is to write HTML directly and drop into Python exactly where something needs to be computed or automated.

![Panehe logo](logo/panehe_medium.png)

## The name

*Panehe* is a Māori word for a small stone adze or hatchet. It appears in the whakataukī (proverb) *“He panehe toki, ka tū te tangitangi kai”* — “A small axe well used brings plenty of food”: a small, simple tool can produce substantial results when applied well. That is the idea behind Panehe: it does what is needed to build the site, and nothing more.

## Panehe and AI

Every general-purpose LLM-based AI tool already knows HTML, Python, JavaScript and CSS. That means an AI assistant needs exactly as little to learn as a human does: no framework-specific documentation to read,  no example project to reverse-engineer — a short README (this file) is enough. It also removes a common failure mode: nothing here to confuse with a similar-but-different template syntax (Liquid vs. Go templates vs. JSX), and no plugin API surface to look up or misremember. Because the source is never compiled into an intermediate representation, a change can be verified exactly as a human would — run the build, read the resulting HTML, and see exactly what came out.

## Status

Personal tool, `v0.3.1`.

## License

Copyright 2026 Peter Bryzgalov. Panehe is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
