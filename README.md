# degututor

中小企業診断士 第1次試験の学習を支援するチューター。

## セットアップ

前提: [mise](https://mise.jdx.dev/) が入っていること。

```
mise trust
mise install
uv sync --locked
```

- `mise trust` / `mise install`: mise.toml の Python と uv を入れる。
- `uv sync --locked`: uv.lock どおりに .venv を作る。

リポジトリへの変更はすべてチケット（dg）を通して行う。詳しくは CLAUDE.md を参照。
