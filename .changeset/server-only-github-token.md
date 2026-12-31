---
"astro-contributors": patch
---

Deprecates the `PUBLIC_GITHUB_TOKEN` environment variable in favor of `GITHUB_TOKEN`, which Astro never exposes to the browser. Rename the variable, as `PUBLIC_GITHUB_TOKEN` stops being read in the release after this one.
