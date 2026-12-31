---
"@chakra-ui/react": patch
---

Fix negative values of semantic spacing tokens. `mx="-gutter"` now negates the
token instead of writing its raw definition, such as `{spacing.4}`, to the CSS.
