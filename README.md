# tree-sitter-onescript

[![CI](https://github.com/grammar-grove/tree-sitter-onescript/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-onescript/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for [OneScript](https://github.com/EvilBeaver/OneScript), maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Taken with its history from [1c-syntax/tree-sitter-onescript](https://github.com/1c-syntax/tree-sitter-onescript). Upstream
changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- The `Execute` statement without parentheses, labels and `Goto`, and `Async`/`Await` are errors.
- A member access on a parenthesized or ternary expression, `(New File(x)).Exists()`, is an error.
- Adjacent string literals and annotations as annotation parameters are errors.
- Comments and preprocessor lines are not nodes of the tree, and there are no queries.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream author's copyright retained.
