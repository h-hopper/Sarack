# Nerd Fonts アイコンの表示（推奨構成）

Sarack 本体には Nerd Fonts のアイコン glyph は収録していません。アイコンが必要な場合は、公式の **Symbols Nerd Font Mono** を Sarack の**第2候補（フォールバック）**に指定する構成を推奨します。

この構成では、通常文字・日本語・Powerline など Sarack が持つ glyph は Sarack のまま表示され、Sarack に無いアイコンだけが Symbols Nerd Font Mono で表示されます。Sarack 側のフォントファイルは変更されません。

## 用意するもの

- Sarack（[GitHub Releases](https://github.com/h-hopper/Sarack/releases) から入手し、OS へインストール）
- Symbols Nerd Font Mono **3.5.1**
  - [Nerd Fonts Releases v3.5.1](https://github.com/ryanoasis/nerd-fonts/releases/tag/v3.5.1) の `NerdFontsSymbolsOnly.zip` を展開し、`SymbolsNerdFontMono-Regular.ttf` を OS へインストールします
  - フォントの family 名は `Symbols Nerd Font Mono` です。**Mono でない版（`Symbols Nerd Font`）とは別物**なので、設定では Mono 版を明示してください（自動フォールバック任せにすると Mono でない版が選ばれる環境があります）

## Windows Terminal

`settings.json` のプロファイルで、`font.face` にカンマ区切りで第2候補を指定します。

```json
"font": {
    "face": "Sarack Mono, Symbols Nerd Font Mono"
}
```

Term 系を使う場合は `"Sarack Term, Symbols Nerd Font Mono"` とします。

## VS Code

`settings.json` にエディタ部と統合ターミナル部の両方を指定します。

```json
"editor.fontFamily": "'Sarack Mono', 'Symbols Nerd Font Mono', monospace",
"terminal.integrated.fontFamily": "'Sarack Mono', 'Symbols Nerd Font Mono'"
```

## Linux

1. Sarack と `SymbolsNerdFontMono-Regular.ttf` を `~/.local/share/fonts` などへ配置し、`fc-cache -f` を実行します
2. 端末アプリのフォント設定で、第1候補に Sarack、第2候補（fallback）に `Symbols Nerd Font Mono` を指定します。端末に fallback 指定欄が無い環境では fontconfig が自動で解決しますが、その場合は Mono 版が選ばれるよう fontconfig の設定（`~/.config/fontconfig/fonts.conf` 等）で `Symbols Nerd Font Mono` を優先させてください

fontconfig での解決は次のように確認できます。

```console
$ fc-match "Sarack Mono,Symbols Nerd Font Mono:charset=f015"
SymbolsNerdFontMono-Regular.ttf: "Symbols Nerd Font Mono" "Regular"
```

## 表示上の注意

- Symbols Nerd Font Mono のアイコンは、そのフォント自身の1セル幅（送り幅1em）で設計されています。ターミナルではセル内に収めて描画されますが、VS Code のエディタ部のようなセル単位でない描画では、アイコンが全角幅で送られる場合があります。アイコン前後の間隔が気になる場合は、まず統合ターミナルのようなグリッド描画での表示を確認してください
- Sarack が内蔵する Powerline glyph（U+E0A0 等）は第2候補より Sarack 側が優先されます。既存のプロンプト表示は変わりません
- Material Design などの補助面 PUA のアイコンも、この構成で表示できます

## 動作確認

- Linux（fontconfig のフォールバック解決）: 確認済み（2026-12）。Sarack に無いアイコンが Symbols Nerd Font Mono で解決され、Sarack 内蔵の Powerline は Sarack が優先されることを確認しています
- Windows Terminal / VS Code: 上記の指定方法で利用できます。表示の最終確認は各環境の実機で行ってください
