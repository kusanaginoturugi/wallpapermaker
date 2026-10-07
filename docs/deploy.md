# デプロイ構成

`main` への push で CI の全ジョブが成功すると、`.github/workflows/ci.yml` の `deploy` ジョブが本番へデプロイする。
本番サーバーの SSH ポートはインターネットに公開しない。GitHub Actions の runner は Tailscale の tailnet に一時参加して接続する。
構成は summa と同じ。

## 接続経路

1. `tailscale/github-action@v3` が OAuth client で runner を tailnet に参加させる。runner には `tag:ci` が付き、ジョブ終了後に自動で消える。
2. runner は CI 専用鍵で `admin@showway-t4g.tailb46b1.ts.net` の `65522` 番へ SSH する。このポートはアプリが動く nspawn コンテナ（Debian 13 / aarch64）の sshd に届く。
3. コンテナ内の `/home/admin/wallpapermaker` で `scripts/deploy.sh` を実行し、`wallpapermaker.service` を再起動する。

手元からは `ssh showway-c-t4g` でコンテナに入れる。

## GitHub Secrets

| 名前 | 内容 |
| --- | --- |
| `TS_OAUTH_CLIENT_ID` | Tailscale OAuth client の ID |
| `TS_OAUTH_SECRET` | Tailscale OAuth client の secret |
| `EC2_SSH_KEY` | CI 専用 SSH 秘密鍵（ed25519、コメント `wallpapermaker-ci`） |

登録・更新は `gh secret set` で行う。値は後から読み出せないので、同じ名前で登録し直すと上書きになる。

```sh
# 対話で入力する（値は画面に表示されない）
gh secret set TS_OAUTH_CLIENT_ID -R kusanaginoturugi/wallpapermaker
gh secret set TS_OAUTH_SECRET -R kusanaginoturugi/wallpapermaker

# 複数行の値（SSH 秘密鍵など）はファイルから入れる
gh secret set EC2_SSH_KEY -R kusanaginoturugi/wallpapermaker < 秘密鍵

# 登録済みの名前を確認する
gh secret list -R kusanaginoturugi/wallpapermaker
```

`--body` で値を直接渡すとシェルの履歴に残るので使わない。

## Tailscale 側の設定

- OAuth client: Settings → Trust credentials。スコープは `Auth Keys` の Write のみ、タグは `tag:ci`。
- Tailscale のポリシーや EC2 ホスト側の設定は summa の `docs/deploy.md` を参照。

## CI 専用鍵

```sh
ssh-keygen -t ed25519 -N "" -C wallpapermaker-ci -f /tmp/wpm_ci
ssh showway-c-t4g 'cat >> ~/.ssh/authorized_keys' < /tmp/wpm_ci.pub
gh secret set EC2_SSH_KEY -R kusanaginoturugi/wallpapermaker < /tmp/wpm_ci
shred -u /tmp/wpm_ci; rm /tmp/wpm_ci.pub
```

鍵を入れ替えるときは、新しい公開鍵を追記して Secret を更新してから、古い公開鍵を `authorized_keys` から消す。

鍵の登録後は、公開鍵がコンテナに入ったことを確認する。

```sh
ssh showway-c-t4g 'grep wallpapermaker-ci ~/.ssh/authorized_keys'
```

## 本番サーバー

| 項目 | 内容 |
| --- | --- |
| 接続 | `ssh showway-c-t4g`（Tailscale 経由で `showway-t4g` の `65522` 番） |
| OS | Debian 13 (trixie) / aarch64 |
| アプリ | `/home/admin/wallpapermaker`（`admin` ユーザー） |
| Ruby | mise の 3.4.8 |
| サービス | `wallpapermaker.service`（systemd、puma） |
| ポート | `3006`（サーバー上の作業ツリーで `config/puma.rb` を書き換えている） |

サーバー上の `config/puma.rb` と `config/environments/development.rb` はローカル変更のままになっている。
これらを変更するコミットを push すると `git pull --ff-only` が失敗するので、その前に `PORT=3006` を systemd の unit に移すこと。

### 必要なパッケージ

PNG 出力に headless Chromium と日本語フォントを使う。

```sh
sudo apt install chromium-headless-shell fonts-noto-cjk
```

`WallpaperExporter` は `/usr/bin/chromium-headless-shell` を最初に探す。

### よく使うコマンド

```sh
# 状態とログ
ssh showway-c-t4g 'systemctl status wallpapermaker --no-pager'
ssh showway-c-t4g 'sudo journalctl -u wallpapermaker -n 100 --no-pager'

# 手動デプロイ（CI と同じ処理）
ssh showway-c-t4g 'bash ~/wallpapermaker/scripts/deploy.sh'

# CI の deploy だけやり直す
gh run rerun <run-id> --failed
```

## トラブルシューティング

- `Load key "/home/runner/deploy_key": error in libcrypto`
  `EC2_SSH_KEY` の中身が秘密鍵として読めない。対話入力で貼り付けて 1 行目しか入っていない場合が多い。`gh secret set EC2_SSH_KEY < 秘密鍵` でファイルから登録し直す。
- `Permission denied (publickey,password)`
  コンテナの `authorized_keys` に公開鍵が入っていない。上の確認コマンドで見る。
- PNG 出力で「Chromium が見つかりません」
  サーバーに `chromium-headless-shell` が入っていない。上のパッケージを入れる。
- PNG の日本語が豆腐になる
  `fonts-noto-cjk` が入っていない。
