# リポジトリガイドライン

- すべてのメソッドに docstring を追加する。
- 新しいユビキタス言語が増えたときや、既存のユビキタス言語の意味が変わったときは、`docs/ubiquitous-language.md` も更新する。

## PR 作成ガイドライン

PR 作成前に以下のコマンドでフォーマットを整える。

```sh
uv run ruff format .
```

次にこちらのコマンドで問題がないことを確認する。

```sh
uv run ruff check .
uv run pyright
uv run pytest
```
