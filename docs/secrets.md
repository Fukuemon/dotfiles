# シークレットの扱い

API のトークンは、macOS のログインのキーチェーンに置き、使うツールの起動のときだけ読む。決めた理由は [ADR 000003](adr/000003-secrets-in-keychain.md) にある。

- サービス名（`-s`）はトークンの名前、アカウント名（`-a`）は `$USER` にする。
- 値は、ファイル、`~/.claude/settings.json` の `env`、コミット、issue と pull request の本文に書かない。
- 下のコマンドの `<名前>` は、末尾の一覧の名前に置き換える。

## 登録と更新

```bash
security add-generic-password -U -a "$USER" -s <名前> -w
```

- `-w` を最後に置き、後に値を書かない。値を対話で尋ねられ、シェルの履歴に残らない（`security add-generic-password -h` の「Specify -w as the last option to be prompted」）。
- `-U` は、同じ名前があれば上書きする。トークンを再発行したときも同じコマンドを流す。

## 読み出し

```bash
security find-generic-password -a "$USER" -s <名前> -w
```

値が標準出力に出る。画面やログに出さないよう、ツールに渡すときは変数か環境変数に入れる。

ツールの起動のときだけ環境変数に入れる関数の例:

```zsh
# 例: some-cli が SOME_TOKEN を読むとき
some-cli() {
  SOME_TOKEN=$(security find-generic-password -a "$USER" -s some-token -w) || return
  SOME_TOKEN=$SOME_TOKEN command some-cli "$@"
}
```

ツールがシェルの関数を通らずに起動されるとき（アプリから起動されるコーディングエージェントと、その子プロセスの MCP サーバーなど）は、ローカルファイル（`~/.config/zsh/90-local.zsh`）で、シェルの起動のときに `export` する。アプリは起動したときのシェルの環境を持つので、トークンを入れ直したらアプリを再起動する。

```zsh
_token=$(security find-generic-password -a "$USER" -s <名前> -w 2>/dev/null) && export <環境変数>=$_token
unset _token
```

登録があるかだけを確かめるときは、`-w` を付けない。値は出ない。

```bash
security find-generic-password -a "$USER" -s <名前> >/dev/null && echo 登録あり
```

## 削除

```bash
security delete-generic-password -a "$USER" -s <名前>
```

## キーチェーンアクセス.app での確認と編集

1. キーチェーンアクセス.app を開き、左の「ログイン」のキーチェーンを選ぶ。
2. 右上の検索に名前を入れる。種類は「アプリケーションパスワード」になる。
3. 項目を開くと、名前、アカウント、作成日と変更日を確認できる。「パスワードを表示」にチェックを入れ、ログインのパスワードを入れると値が見える。
4. 「アクセス制御」のタブで、確認せずに読めるアプリを変えられる。`security` から読むと許可のダイアログが出るときは、「常に許可」を選ぶ。

## 新しい端末での入れ直し

ログインのキーチェーンは iCloud で同期されない（iCloud キーチェーンとは別のキーチェーンである）。新しい端末では、末尾の一覧のトークンを、発行元で再発行するか控えから写して、1 つずつ登録し直す。

1. 一覧の名前ごとに「登録と更新」のコマンドを流す。
2. 「読み出し」の登録の確認のコマンドで、全部が登録されたことを確かめる。
3. 例外として `export` するトークンを使うアプリを再起動する。

## トークンの名前の一覧

値はここに書かない。端末に固有で公開できないトークンは、ローカルファイルの側（`docs/local/`）の一覧に書く。

| 名前（サービス名） | 環境変数 | 使うもの | 読むとき |
| --- | --- | --- | --- |
| `kickflow-access-token` | `KICKFLOW_ACCESS_TOKEN` | Kickflow の MCP サーバー | 例外: シェルの起動のとき（コーディングエージェントが MCP サーバーに渡す） |
| `redmine-api-key` | `REDMINE_API_KEY` | Redmine の API を呼ぶ CLI | ツールの起動のとき |
| `gitlab-private-token` | `GITLAB_PRIVATE_TOKEN` | GitLab の API を呼ぶ CLI とスクリプト | ツールの起動のとき |
