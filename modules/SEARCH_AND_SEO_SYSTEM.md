# Search and SEO System

This optional module covers two related but separate capabilities: public-page discoverability in external search engines, and search inside a product. Load only the parts the product needs. A brochure site may need public SEO without an internal search box; a private dashboard may need internal search without public indexing.

## 1. Choose the applicable system

| Product need | Use | Do not add by default |
|---|---|---|
| Public pages should be discoverable in web search | Public SEO guidance in Section 2 | SEO directives on private dashboard data |
| A small site or app needs a few suggestions | Bounded autocomplete in Section 3 and the existing UI recipe | Boolean grammar or a separate search cluster |
| People search large, changing, or multi-faceted data | Index and ranking design in Sections 4–6 | A fixed vendor, database, cache, or latency target |
| Users explicitly need query operators | The optional Boolean grammar in Section 4 | Parsing every query as a programming language |

## 2. Public SEO is not access control

Apply public SEO only to pages the owner intends to publish and index. Use the existing CMS fields for page titles, descriptions, Open Graph previews, and canonical URL configuration where they fit the product. Emit metadata in the server-rendered document when the framework supports it; avoid depending on client-only changes for essential page metadata.

- Use a canonical URL when duplicate or variant URLs need a preferred public URL. Keep redirects, sitemap entries, and canonical signals consistent.
- Use `robots.txt` to manage crawler access, not to protect private pages. A blocked page can still have its URL discovered. Use authentication for private content; use `noindex` when a crawlable page should not appear in results.
- Generate a sitemap when it helps the site, such as for a large, complex, new, or media-rich public site. A sitemap is a discovery hint, not a guarantee of crawling, indexing, or ranking.
- Add structured data only when it accurately describes visible page content and is useful for the page type. Do not fabricate review, product, or organization facts.
- Keep titles and descriptions accurate and useful. Do not promise a ranking position or treat repeated keywords as an SEO algorithm.
- The CMS `keywords` field can remain for internal or other integrations, but do not present the HTML meta-keywords tag as a Google ranking or indexing factor.
- Do not expose authenticated search results, tenant data, private route names, or user-specific pages through public metadata or sitemaps.

Google Search Central explains that `robots.txt` controls crawling rather than reliably hiding URLs, that `noindex` requires crawler access to the page, and that sitemaps may help larger or more complex sites without guaranteeing indexing. See [robots.txt guidance](https://developers.google.com/search/docs/crawling-indexing/robots/intro), [blocking indexing with `noindex`](https://developers.google.com/search/docs/crawling-indexing/block-indexing), [sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview), [canonicalization](https://developers.google.com/search/docs/crawling-indexing/canonicalization), and [supported meta tags](https://developers.google.com/search/docs/crawling-indexing/special-tags).

## 3. Small search and autocomplete

For a compact dataset or a small suggestion box, begin with the application's existing database and search capabilities. Choose fields, matching behavior, and ordering from the product task. An autocomplete may return up to five suggestions; specify whether the user expects newest items, best text matches, or another order. Do not silently call relevance-ranked suggestions “latest.”

- Debounce keystrokes when requests would otherwise be wasteful, cancel or ignore stale requests, and cap the suggestion count.
- Support keyboard navigation, Enter to choose, Escape to close, focus visibility, and an announced result count or state where appropriate.
- Provide distinct loading, empty, error, and success states. Avoid exposing a result count or suggestion that leaks records the current user cannot view.
- A subtle transition or loading indicator is optional. Respect reduced-motion settings and keep the input usable while motion runs.
- Avoid unbounded substring scans and unindexed filters on large tables. Inspect the actual query plan and database capabilities before changing the storage or search architecture.

The existing [Search Autocomplete with Debounced Suggestions](../design-system/03_UI_COMPONENTS_LIBRARY.md#inp-6-search-autocomplete-with-debounced-suggestions) is the visual starting point; it is a pattern, not a mandatory style.

## 4. Optional Boolean query syntax

Add Boolean operators only when users search a sufficiently large or complex set of records and need explicit combinations. Ordinary storefront search, a one-table admin filter, or a small public site usually does not need this syntax.

If enabled, start with a small, documented grammar:

```text
Query      := OrExpression
OrExpression  := AndExpression (OR AndExpression)*
AndExpression := UnaryExpression (AND UnaryExpression)*
UnaryExpression := NOT UnaryExpression | Primary
Primary    := WORD | QUOTED_PHRASE | ( Query )
```

Operator words are case-insensitive. Precedence is `NOT`, then `AND`, then `OR`; parentheses override precedence. Require explicit `AND` and `OR` in the first version rather than guessing at implicit operators. Quoted phrases match as one phrase. Unsupported syntax should return a clear validation message instead of being reinterpreted as raw query text.

Example: `"fraud detection" AND (analytics OR payments) AND NOT "test data"`.

Implementation rules:

1. Tokenize with a bounded parser and produce a typed abstract syntax tree (AST). Never use `eval`, execute a user-supplied regular expression, or concatenate raw query text into SQL, Mongo filters, or a search-service expression.
2. Allowlist searchable fields and operators. Limit query bytes, token count, nesting depth, result count, and execution time. Reject malformed or excessively complex expressions.
3. Translate AST nodes through parameterized database queries or the selected search client's structured query API. Keep the parser separate from vendor-specific query translation.
4. For protected or tenant-scoped data, apply authentication, authorization, and the applicable tenant/resource constraints before matching, counting, highlighting, or returning results. Public and single-tenant search should use only the controls its data boundary requires; never fetch protected global results and filter them in the browser.
5. Escape highlighted text before rendering it as HTML. Redact sensitive query text from logs and scope caches by every result-affecting authorization or query dimension that exists in the product.

## 5. Ranking, indexing, and database cost

Select the ranking that matches user intent. A “latest” feed normally sorts by a trusted timestamp with a stable tie-breaker; a catalog or knowledge search may rank text relevance first and use recency only as a secondary signal. Explain this choice in the feature plan.

- Index fields that are actually searched, filtered, joined, and sorted. Prefer a small set of useful compound indexes over indexing every column.
- Use query-plan inspection and representative data to find full scans, excessive sorting, and costly count operations. Paginate large result sets with the pagination strategy supported by the existing stack.
- Measure request latency and database load at realistic data size and concurrency. Set a per-product target from user expectations and observed baselines; never promise generic “5 ms” or “10 ms” results.
- Add caching only when repeated requests justify it. Cache keys must include the authorization and query dimensions that affect results; define invalidation and acceptable staleness.
- Consider a dedicated inverted-index search service and asynchronous index sync only after database-native search misses the measured target or the data volume/write pattern justifies the operational cost.
- Keep the existing [high-scale search/CQRS example](./ADVANCED_SYSTEM_DESIGNS_AND_HIGH_SCALE_PATTERNS.md) as an optional reference. It is not a default architecture or a performance guarantee.

## 6. Motion and visual references

Select motion by task and current design language. Login-form transitions belong only to products with authentication; tab-indicator and slot-reel motion belongs only where it clarifies navigation; 3D previews belong only where spatial product or place information helps the user decide; booking motion belongs only to a booking workflow. Do not install every effect in every website.

Before adding a new choreography from an external reference, inspect the actual video or a sufficiently complete set of screenshots. If only a title, caption, or thumbnail is available, record it as an unverified lead and do not invent timing, easing, states, or visual mechanics. Once selected, use the existing [Animation QA](../quality/ANIMATION_QA.md), preserve keyboard access and final data state, honor reduced motion, and provide an appropriate lightweight fallback for constrained devices.

## 7. Existing references

- Public CMS metadata defaults: [CMS Engine](./CMS_ENGINE.md#23-website-details-studio--global-brand-cascading).
- High-scale feed and inverted-index patterns: [Advanced System Designs](./ADVANCED_SYSTEM_DESIGNS_AND_HIGH_SCALE_PATTERNS.md).
- Data table filtering and pagination: [Data Table and Cards System](./DATA_TABLE_AND_CARDS_SYSTEM.md).
- Search input visual recipe: [UI Components Library](../design-system/03_UI_COMPONENTS_LIBRARY.md).
- Motion selection and verification: [Animation QA](../quality/ANIMATION_QA.md).
- 3D performance and fallback patterns: [Three.js 3D Model Architecture](../design-system/THREEJS_3D_MODEL_ARCHITECTURE_AND_INSPECTION_SYSTEM.md) and [Low-Bandwidth Performance](./LOW_BANDWIDTH_AND_EXTREME_PERFORMANCE_ENGINE.md).
