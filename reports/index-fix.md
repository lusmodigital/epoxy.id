# Index Fix Report

- Mode: apply
- Fixes: canonical, noindex, title, meta_description, images_alt, schema, sitemap
- Files scanned: 4
- Files changed: 3

## Changes by fix

| Fix | Changes |
|---|---:|
| canonical | 3 |
| meta_description | 3 |
| schema | 3 |

## Self-verification (audit before vs after)

| Verdict | Before | After |
|---|---:|---:|
| WORTHY | 0 | 3 |
| FIX-FIRST | 1 | 0 |
| NOT-INDEXABLE | 3 | 1 |
| Regressions | - | 0 |

## Per-file (first 200)

| File | Changes |
|---|---|
| `category/uncategorized/index.html` | canonical inserted -> https://epoxy.id/category/uncategorized/, meta description inserted (85), BreadcrumbList JSON-LD injected |
| `hello-world/index.html` | canonical -> https://epoxy.id/hello-world/, meta description inserted (85), BreadcrumbList JSON-LD injected |
| `index.html` | canonical inserted -> https://epoxy.id/, meta description inserted (85), BreadcrumbList JSON-LD injected |
