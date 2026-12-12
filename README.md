# degututor

中小企業診断士 第1次試験の学習を支援するチューター。

## セットアップ

前提: [mise](https://mise.jdx.dev/) が入っていること。

```sh
mise trust
mise install
mise exec -- uv sync --locked
```

- `mise trust` / `mise install`: mise.toml の Python と uv を入れる。
- `mise exec -- uv sync --locked`: mise の入れた uv で、uv.lock どおりに .venv を作る。シェルで mise を有効にしていれば（`mise activate`）、`uv sync --locked` だけでもよい。

リポジトリへの変更はすべてチケット（dg）を通して行う。詳しくは CLAUDE.md を参照。
