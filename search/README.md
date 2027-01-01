# Search

This site uses a client-side search implementation designed for a static Hugo blog. Search runs in the header on desktop and mobile; there is no required dedicated search page.

## Architecture

The search flow has four parts:

1. Hugo generates `/index.json` from [`layouts/index.json`](../layouts/index.json).
2. The JSON index contains one record for every regular page in the `posts` section.
3. The header partial adds a search form and a results dropdown for each responsive layout.
4. [`main.js`](../themes/catective/assets/js/main.js) loads the index, searches it in the browser, renders results, and handles article highlighting.

The JSON output is enabled in [`hugo.toml`](../hugo.toml):

```toml
[outputs]
home = ["HTML", "JSON", "RSS", "Sitemap"]
```

## Index contents

Each indexed post contains:

- `title`: post title
- `url`: relative post URL
- `summary`: plain-text summary, with HTML entities decoded
- `content`: plain text from the complete rendered article
- `date`: ISO-like date used for display and tie-breaking
- `tags`: post tags
- `categories`: post categories

The full `content` field is what makes text such as `Rust Cohle`, when it appears deep in an article, searchable. This makes the index larger than a summary-only index, but it is appropriate for the current small blog. For a much larger archive, Pagefind would be a better fit because it builds a compressed search index instead of sending every article's text to the browser.

## Search behavior

Queries are split on whitespace and matched case-insensitively. Every query term must appear somewhere in the post's title, summary, content, tags, or categories.

Results are ranked with these priorities:

- title match: highest weight
- tag match
- category match
- full-content match
- summary match

The first eight matching posts are displayed. Results show the title and a short excerpt centered around the first matching term. Matching terms are rendered with a `<mark>` element; result text is inserted with DOM APIs rather than `innerHTML`.

The desktop and mobile forms share one `index.json` request through `InlineSearch.indexPromise`, so both forms do not download the same index twice on one page.

## Article navigation and highlighting

A result link includes the query temporarily as a `highlight` URL parameter, for example:

```text
/posts/dark-mode/?highlight=rust
```

When the article loads, `highlightArticleSearch()`:

1. Finds the article content (`main.custom-prose` or `article.custom-prose`).
2. Finds matching text nodes, skipping scripts, styles, and existing marks.
3. Wraps matches in temporary `<mark>` elements.
4. Scrolls smoothly to the first match.
5. Removes `highlight` from the address bar with `history.replaceState()`, without reloading.
6. Removes the temporary marks after five seconds.

The normal browser navigation is intentional. Posts remain ordinary HTML pages, which preserves SEO, direct links, accessibility, browser history, and simple static hosting.

## Build and development

Run the production-style build with:

```powershell
bun run build
```

This runs:

1. Tailwind CSS compilation.
2. Hugo generation, including `/index.json`.
3. Pagefind generation used by the existing dedicated search template.

For local development, use:

```powershell
bun run build:dev
```

If Hugo chooses a different port, another Hugo process is already listening on port `1313`. Stop that process or start Hugo explicitly with `hugo server -D --port 1313`.

## Maintenance checklist

When changing search behavior:

- Keep the JSON fields and JavaScript field names in sync.
- Run `bun run build` after editing the Hugo template or search JavaScript.
- Check that `public/index.json` contains the expected post text.
- Test a title search, a deep-content search, a tag/category search, and a no-results query.
- Test both desktop and mobile header forms.
- Test clicking a result, scrolling to the first match, URL cleanup, and highlight removal after five seconds.
- Do not edit generated files under `public/` directly; rebuild them instead.

## Current limitations

- Matching is substring-based, not fuzzy. Typos such as `Ruts` will not match `Rust`.
- All indexed post content is downloaded to the browser.
- There is no pagination beyond the first eight results.
- The result excerpt shows the first matching context, while the article highlights all matching occurrences temporarily.
- Search requires JavaScript. The form still has a `/search/` action as a fallback, but the inline experience is JavaScript-driven.
