# AST Workshop Rules

- This repo is a unified shell with two source roots: `android/` and `ios/`.
- Run `ast-index stats` in each platform root before the first search.
- Use `ast-index` from `android/` for Android work and from `ios/` for iOS work.
- Do not rely on mixed repo-root indexing.
- Use grep only as fallback after `ast-index` returns no useful result.
