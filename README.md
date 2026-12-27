# tree-sitter-potion

The [tree-sitter](https://tree-sitter.github.io) grammar for [Potion](https://github.com/potion-language/potion), with queries
for highlighting, indentation, brackets, the outline and text objects.
[The Zed extension](https://github.com/potion-language/zed-potion) uses it.

```bash
npm install          # the tree-sitter CLI, once
npx tree-sitter generate
npx tree-sitter test
```

Commit the generated `src/` too: editors compile `src/parser.c`. Editors load the grammar from a
commit, so after a change commit and push here, then run `sync.sh` in `zed-potion`.
