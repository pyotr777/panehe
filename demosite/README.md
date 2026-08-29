# Panehe demo site

The smallest example that exercises every core feature of Panehe.

```
python panehe.py demosite/rawsite -o demosite/site
```

`rawsite/` is the source; `site/` is the build output (also committed, so you
can look at the result without running anything).

## What it shows

| File | Demonstrates |
| --- | --- |
| `_include/header.html` | `include()` with a parameter (`title`), and a default via `params.get()` |
| `_include/header.html` → `_include/nav.html` | an include nested inside another include, with the parameter forwarded on |
| `index.html` | build-time `glob` over `posts/*`, then `include()` on each post just to read back its rendered `<title>` |
| `posts/hello-world/index.html` | a page two directories deep — `include()` paths are always relative to the file calling it, so nested pages need `../../` to reach `_include/` |
| `_include/footer.html` | `page_file` vs `__file__`: reading the current top-level page's name from inside a shared template |
| `css/`, `img/` | anything that isn't `.html`/`.htm` is copied to the output unchanged |
