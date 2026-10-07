# Wallpapermaker

Markdown で書いた技術メモやチートシートを、PC 向け壁紙 PNG に変換する Rails アプリです。

## MVP 機能

- Markdown 入力とプレビュー
- 壁紙サイズ切替: `1920x1080`, `2560x1440`, `3840x2160`
- 段組切替: `1-4 columns`
- テーマ切替: `light`, `dark`
- 密度切替: `normal`, `dense`
- headless Chromium による PNG 出力

## 起動

```bash
bin/setup
bin/rails server
```

ブラウザで `http://localhost:3000` を開くと、編集画面とプレビューを確認できます。

## PNG 出力要件

PNG 書き出しには headless 実行可能な Chromium が必要です。
この実装では `/usr/bin/chromium-headless-shell` を優先し、なければ `/usr/bin/chromium` などを利用します。
Debian の場合は `apt install chromium-headless-shell fonts-noto-cjk` で入ります（日本語フォントがないと文字化けします）。

## テスト

```bash
bin/rails test
bin/rubocop
```

## デプロイ

`main` に push すると、CI が通ったあとに Tailscale 経由で本番（`showway-t4g` の nspawn コンテナ）へ自動デプロイされます。
構成・Secrets・サーバー側の準備は [docs/deploy.md](docs/deploy.md) を参照してください。
