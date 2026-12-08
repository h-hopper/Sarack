# Contributing to Sarack

Sarackの変更は、保護された `main` に対するPull Requestで管理します。設計・ビルド・リリースについては [DESIGN.md](docs/DESIGN.md)、[BUILD.md](docs/BUILD.md)、[RELEASE.md](docs/RELEASE.md) を参照してください。

## コミットメッセージ / Commit messages

コミットの件名は英語の Conventional Commits 形式 `type(scope): summary` とします。scopeは必要に応じて付け、変更内容を具体的かつ簡潔な英語の命令形で示します。必要な理由や互換性への影響は本文に記載します。

| Type | 用途 |
| --- | --- |
| `feat` | 新機能・新しいフォントファミリーやバリアント |
| `fix` | 不具合、字形、表示、互換性の修正 |
| `build` | 上流フォントや依存関係の更新、ビルド・パッケージ処理の変更 |
| `refactor` | 挙動を変更しない内部整理 |
| `docs` | ドキュメントや説明の変更 |
| `test` | 検証・テストの変更 |
| `ci` | CIワークフローの変更 |
| `chore` | その他の保守、リリース準備 |

Examples:

```text
build(deps): update Sarasa Gothic to v1.0.44
feat: add Nerd Fonts variants
fix: correct Powerline glyph alignment
chore(release): prepare v0.1.2
```

- コミットは一つの論理的な変更を単位とし、不可分な実装・テスト・文書は一緒に変更してよい。
- Squash mergeでmainに作成するコミットにも同じ形式を適用する。
- 共同作成者の記録は実質的な寄与に基づき、コミット操作だけを行ったツールを共同作成者として扱わない。
- 既存の公開済み履歴を新しい形式に合わせて書き換えない。
- コミットのtypeは変更内容の分類であり、Release versionの増分は [Versionと公開方針](docs/RELEASE.md#1-versionと公開方針) に従い別途決定する。

English summary: Use English Conventional Commits subjects, with optional scopes, imperative summaries and logically scoped changes. This also applies to squash-merge commit subjects. Release versions are determined separately according to the release policy.
