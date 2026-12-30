---
"astro-contributors": minor
---

Makes the `githubRepo` prop of `<ContributorList>` required.

⚠️ **BREAKING CHANGE:** `<ContributorList>` no longer shows the contributors of `withastro/docs` when `githubRepo` is left out. Set the prop to your repository:

```diff
- <ContributorList />
+ <ContributorList githubRepo="owner/repo" />
```

If you relied on the default, pass `githubRepo="withastro/docs"`.
