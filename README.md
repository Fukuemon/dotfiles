# dotfiles

macOS の開発環境設定。

|            |                                                                                                                                 |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 配置       | [chezmoi](https://www.chezmoi.io/)（`mode = "symlink"`）                                                                        |
| パッケージ | [mise](https://mise.jdx.dev/)（aqua バックエンド）/ [devbox global](https://www.jetify.com/devbox)（Nix）/ Homebrew（GUI のみ） |
| シェル     | zsh + [sheldon](https://github.com/rossmacarthur/sheldon) + Powerlevel10k                                                       |
| 端末       | Ghostty / zellij / yazi / Neovim（LazyVim）                                                                                     |

## セットアップ

```bash
ghq get Fukuemon/dotfiles
cd "$(ghq root)/github.com/Fukuemon/dotfiles"
./setup.sh
```

`DRY_RUN=1 ./setup.sh` で実行内容だけ確認できる。

`setup.sh` の処理順:

1. mise を導入する
2. mise で chezmoi と CLI 群を導入する
3. devbox global を `devbox/global-packages.txt` に同期する
4. `chezmoi apply` で `~` に配置する
5. sheldon のプラグイン取得と atuin への履歴取り込みを行う

## リポジトリ構成

```
.chezmoiroot                    "home" — chezmoi のソースルートを home/ に固定する
home/                           chezmoi の管理対象。~ に配置されるものだけを置く
├── .chezmoi.toml.tmpl          chezmoi 自身の設定（sourceDir / mode）を生成する
├── .chezmoiignore              リポジトリには置くが ~ には配らないもの
├── .chezmoiremove              管理をやめたファイルを ~ から削除する宣言
├── dot_zshrc.tmpl              → ~/.zshrc（実体のファイル）
├── dot_zprofile                → ~/.zprofile
├── dot_p10k.zsh                → ~/.p10k.zsh
├── dot_gitconfig.tmpl          → ~/.gitconfig（実体のファイル。末尾で ~/.gitconfig.local を include）
├── dot_gitignore               → ~/.gitignore（core.excludesfile）
├── dot_aerospace.toml          → ~/.aerospace.toml
├── dot_claude/                 → ~/.claude/（settings.json の宣言したキー）
├── dot_cursor/                 → ~/.cursor/（mcp.json）
└── dot_config/                 → ~/.config/
    ├── zsh/                      .zshrc から切り出した設定と自作関数
    ├── sheldon/plugins.toml      zsh プラグイン
    ├── mise/config.toml          ランタイムと CLI の宣言
    ├── atuin/config.toml         履歴検索
    ├── nvim/                     LazyVim
    ├── yazi/                     ファイルマネージャ
    ├── lazygit/config.yml        git の TUI（delta をページャに使う）
    ├── worktrunk/config.toml.tmpl  git worktree の置き場所（<repo>/.wt/<branch>。実体のファイル）
    ├── ghostty/                  ターミナル
    └── zellij/                   マルチプレクサ

devbox/global-packages.txt      devbox global の宣言（唯一の真実。全マシン共通）
scripts/devbox-global-sync.sh   上記を devbox に反映する（ローカル除外あり。後述）
scripts/ai-config-sync.sh       AI CLI の設定を ~ から取り込み直す
docs/                           ADR と運用メモ
setup.sh                        ブートストラップ
```

`home/` の外にあるもの（`docs/` `scripts/` `setup.sh` `README.md`）は `.chezmoiroot` によって chezmoi の管理対象から外れる。

### マシンごとに違う設定

このリポジトリは public なので、公開したくない値（identity・ホスト名・クラウドのリソース名など）はコミットしない。マシン固有の設定は `.gitignore` したローカルファイルに閉じ込め、共有設定の側には「あれば読む」だけを書く。

| ローカルファイル（gitignore）      | 配置先                       | 読まれ方                                        |
| ---------------------------------- | ---------------------------- | ----------------------------------------------- |
| `home/dot_gitconfig.local`         | `~/.gitconfig.local`         | `~/.gitconfig` 末尾の `[include]`（最後 = 上書き可） |
| `home/dot_config/zsh/90-local.zsh` | `~/.config/zsh/90-local.zsh` | `.zshrc` が番号順に source する（90 番 = 最後）  |
| `home/dot_config/yazi/local.lua`   | `~/.config/yazi/local.lua`   | `init.lua` が `dofile` で読み hops に追記する     |
| `home/dot_config/worktrunk/local.toml` | `~/.config/worktrunk/config.toml` の末尾 | `config.toml.tmpl` が `chezmoi apply` のときに取り込む（worktrunk はユーザーの設定を 1 つのファイルからしか読まない） |
| `home/dot_config/mise/conf.d/local.toml` | `~/.config/mise/conf.d/local.toml` | mise が `config.toml` に加えて `conf.d/*.toml` を読む |
| `devbox/global-packages.local-exclude.txt` | （配置しない）       | `devbox-global-sync.sh` が読み、書いたパッケージを add 対象から外す |

`.gitignore` されたファイルにも chezmoi は symlink を張る（chezmoi は git を見ない）。**管理下に置きながら push はされない**。どれも無くても壊れない（git は無い include を無視し、zsh の glob は `(N-.)`、yazi は `pcall`、worktrunk のテンプレートは `stat`）。

端末固有のメモは `docs/local/`（gitignore）に置く。

ローカルファイルを Git で残すときは、別の private のリポジトリに同じパスで置き、このリポジトリの同じパスへ symlink を張る。chezmoi は source の symlink を辿り、`~` には今と同じリンクを張る。

## 日常運用

### 設定を変更する

`mode = "symlink"` のため、`~/.zprofile` などは実体のコピーではなくリポジトリへの symlink になっている。

- **リポジトリのファイルを編集すれば即座に反映される。`chezmoi apply` は不要。**
- `chezmoi apply` が必要なのは、管理するファイルが増減したときだけ。
- 例外として、ツールが書き込むファイルは、`.tmpl` を付けて実体のファイルで置く。symlink のままだと、ツールの書き込みがリポジトリのファイルに入る。編集したら `chezmoi apply` を実行する。ツールが書き足した行は、次の `chezmoi apply` で消える。

  | ファイル | 書き込むツール |
  | --- | --- |
  | `~/.gitconfig`（`home/dot_gitconfig.tmpl`） | `git config --global`、`git lfs install`、actions/checkout |
  | `~/.zshrc`（`home/dot_zshrc.tmpl`） | ツールのインストーラー（`wt config shell install` など） |
  | `~/.config/worktrunk/config.toml`（`home/dot_config/worktrunk/config.toml.tmpl`） | なし。`local.toml` を取り込むためにテンプレートにしている |

- `~/.gitconfig` について。`home/dot_gitconfig.tmpl` を編集したら `chezmoi apply` を実行する。`git config --global` で書いた値は `~/.gitconfig` にだけ入り、次の `chezmoi apply` で消えるので、残す値は `home/dot_gitconfig.tmpl` か `~/.gitconfig.local` に書く。
  - symlink のままだと、self-hosted runner の actions/checkout が一時の HOME に symlink を作り直し、`safe.directory` の行を `home/dot_gitconfig` に書き足す。

```bash
chezmoi diff          # ~ とリポジトリの差分を見る
chezmoi apply         # リポジトリの内容を ~ に反映する
chezmoi add ~/.foo    # 新しい設定ファイルを管理下に入れる
chezmoi managed       # 管理対象を一覧する
```

エイリアス: `cm` `cmd`（diff）`cma`（apply）`cme`（edit）`cmcd`（ソースへ cd）

### ツールを追加する

| 追加先                             | 対象                                   | 反映                                   |
| ---------------------------------- | -------------------------------------- | -------------------------------------- |
| `home/dot_config/mise/config.toml` | ランタイムと大半の CLI                 | `mise install`                         |
| `devbox/global-packages.txt`       | mise/aqua に無いもの                   | `bash ./scripts/devbox-global-sync.sh` |
| Homebrew                           | GUI アプリ（cask）と OS 統合が強いもの | `brew install`                         |

### AI CLI の設定（Claude Code / Codex CLI / Cursor）

設定は CLI 自身やツール（Orca、`rtk init`、herdr、plugin の導入、`/config`）も書き換える。ツールが書く値は宣言せず、ツールに任せる。

- `~/.claude/settings.json` は、[modify_private_settings.json](home/dot_claude/modify_private_settings.json) に書いたキーだけを書き換える。`hooks`、`statusLine`、`permissions.allow` は宣言しない。キーを変えるときは、このファイルを直接編集する。トークンなどの秘密の値は、このファイルにも `env` にも書かず、キーチェーンに置く（[docs/secrets.md](docs/secrets.md)）。
- `~/.cursor/mcp.json` は、symlink ではなく **`~` の実体を取り込み直す**。
- `~/.apm/apm.yml`、`~/.claude/CLAUDE.md`、`~/.claude/output-styles/` は、chezmoi では置かない。[agent-harness](https://github.com/Fukuemon/agent-harness) の `scripts/apply-global.mjs` が置く（下記）。

```bash
bash ./scripts/ai-config-sync.sh   # mcp.json を取り込み直す
chezmoi diff                       # 空になるのが正常
```

#### 誰が書くか

| 設定 | 書くもの | 新しい端末で入れる方法 |
| --- | --- | --- |
| settings.json の宣言したキー | chezmoi（`modify_private_settings.json`） | `chezmoi apply` |
| `~/.cursor/mcp.json` | chezmoi（実体を取り込み直す） | `chezmoi apply` |
| `~/.apm/apm.yml`、`~/.claude/CLAUDE.md`、`~/.claude/output-styles/` | agent-harness の `scripts/apply-global.mjs` | `node scripts/apply-global.mjs --init`（agent-harness の main の checkout で） |
| `~/.claude/rules/`、`~/.claude/skills/`、`~/.claude/hooks/global/`、`~/.codex/AGENTS.md` と、それを呼ぶ settings.json の `hooks` | apm（agent-harness のパッケージ global） | `apply-global.mjs` が `apm install -g` と `apm compile -g` を流す |
| settings.json の `hooks` の `rtk hook claude`、`~/.codex/hooks.json`、`~/.cursor/hooks.json` の rtk の行 | rtk | `rtk init -g`、`rtk init -g --codex`、`rtk init -g --agent cursor` |
| settings.json の `hooks` と `statusLine` の Orca の行、`~/.codex/hooks.json` の Orca の行 | Orca | Orca を起動すると書く |
| settings.json の `hooks` の `SessionStart` の herdr の行 | herdr | herdr の導入のときに書く |
| settings.json の `hooks` の `Notification` と `Stop` の `osascript` の通知 | 手書き | 手で書く。どのリポジトリも持たない |
| settings.json の `permissions.allow` | Claude Code（承認の操作） | 端末ごとに溜まる。入れない |
| `enabledPlugins` のうち宣言していないもの、`extraKnownMarketplaces` | Claude Code（`/plugin`） | `/plugin` で入れる |

この一覧と実際がずれても、気づく仕組みは無い。新しいツールが設定を書き込むようになったら、この表に足す。

| 管理しない | 理由 |
| --- | --- |
| `~/.codex/auth.json`、`~/.claude/.credentials.json` | 認証情報 |
| `~/.codex/config.toml` | `projects.<絶対パス>` の信頼リストで、端末の状態 |
| `projects/`、`sessions/`、`history.jsonl` | セッションの履歴 |
| `plugins/`、`extensions/` | ツールが管理する実体（サイズも大きい） |

#### 規約、skill、output style

global の規約、skill、output style は、agent-harness のパッケージ global が持つ。`~/.apm/apm.yml`、`~/.claude/CLAUDE.md`、output style へのリンクも、agent-harness の `scripts/apply-global.mjs` が置く。chezmoi はどれも置かない。

```bash
ghq get Fukuemon/agent-harness
cd "$(ghq root)/github.com/Fukuemon/agent-harness"
node scripts/apply-global.mjs --init   # apm.yml、CLAUDE.md、output style のリンクを置き、apm install -g と apm compile -g を流す
```

規約と skill を直すときは、agent-harness の `packages/global/` を編集する。配り直す方法は agent-harness の `packages/global/skills/fix-global-harness/SKILL.md` にある。

> **注意**: 以前の構成で chezmoi が置いた `~/.codex/AGENTS.md` は、apm が手書きのファイルとして扱い、上書きしない。移行する端末では、`apm compile -g` の前に 1 度だけ消す。
>
> ```bash
> rm ~/.codex/AGENTS.md
> ```

> **注意**: `chezmoi apply` は既存ファイルを**バックアップせず上書きする**（別 destination で実測）。`.bak` を作るのは `rtk init` だけで、chezmoi は退避を残さない。すでに Claude Code / Cursor を使っていて独自の設定があるマシンで初めて適用するときは、先に差分を確認する。
>
> ```bash
> chezmoi diff                  # 何が変わるかを見る
> chezmoi apply --dry-run -v    # 実際に書き込む内容を確認する
> chezmoi apply --interactive   # ファイルごとに y/n で判断する
> ```

### プラグイン・履歴

```bash
sheldon lock --update   # zsh プラグインを取得・更新する
nvim                    # 起動時に lazy.nvim がプラグインを導入する（:Lazy update で更新）
ya pkg upgrade          # yazi のプラグインを更新する
zsh-cache-clear         # zsh の初期化キャッシュを捨てて起動し直す
```

## 規約

破ると壊れるもの、または再現性を失うもの。理由は [ADR 000002](docs/adr/000002-zsh-startup-and-chezmoi.md) を参照。

### 野良インストールを作らない

`go install` や `cargo install` で入れたものはどこにも宣言が残らず、新しいマシンで再現できない。CLI を足すときは必ず `mise/config.toml` か `devbox/global-packages.txt` に宣言する。

### `.zshrc` の読み込み順を変えない

```
1. p10k instant prompt        先頭固定。標準出力を出す処理より前
2. PATH / 環境変数
3. PATH の掃除                 mise より前（mise が PATH を保存して cd のたびに組み直すため）
4. devbox / mise の有効化      ここで sheldon が PATH に載る
5. compinit                   fzf-tab より前
6. sheldon source             プラグイン本体
7. 各ツールの init             fzf は fzf-tab(6) より後、atuin は fzf より後
8. ~/.config/zsh/*.zsh        キーバインドが 7 に依存する
```

`sheldon` は devbox global 配下にあるため、4 より前に呼ぶと PATH 上に存在せず、プラグインが丸ごと無効になる（`eval ""` はエラーにならないので気付けない）。

### 環境をスナップショットするコマンドをキャッシュしない

`~/.cache/zsh/` にキャッシュしてよいのは、引数だけで出力が決まる純粋なコマンドだけ。実行時の環境を読んで出力に埋め込むコマンド（`devbox global shellenv` など）をキャッシュすると、生成時の環境変数が以後すべてのシェルに焼き付く。

### zellij の判定に `SHLVL` を使わない

zellij のサーバはデーモンとして動くため、ペイン内のシェルは `SHLVL` を継承せず **`SHLVL=1` で起動する**。ペイン内かどうかは `ZELLIJ`（ペインでは `ZELLIJ=0`）で判定する。

## zsh

### 構成

`dot_zshrc.tmpl` には順序が意味を持つものだけを置く。順序に依存しない設定は `dot_config/zsh/` に切り出し、`.zshrc` が番号順に読み込む。

| ファイル             | 内容                                  |
| -------------------- | ------------------------------------- |
| `05-autoload.zsh`    | `functions/` 配下を autoload 宣言する |
| `10-options.zsh`     | 履歴と `setopt`                       |
| `20-completion.zsh`  | fzf-tab の `zstyle`                   |
| `30-keybindings.zsh` | ZLE への登録とキー割り当て            |
| `40-aliases.zsh`     | エイリアス                            |
| `90-local.zsh`       | マシン固有（`.gitignore`。無くてもよい） |

`scripts/` ではなくここに置くのは、`scripts/` が `home/` の外にあり `~` へ配置されないため。`.zshrc` から安定したパスで読むには `~/.config/zsh/` に配る必要がある。

### 自作関数

`dot_config/zsh/functions/` に **ファイル名 = 関数名** で 1 つずつ置く。

| 関数              | 内容                                                 |
| ----------------- | ---------------------------------------------------- |
| `ghq-new`         | GitHub にリポジトリを作成し、ghq で取得して cd する  |
| `fzf-src`         | ghq のリポジトリへ移動する（ZLE ウィジェット）       |
| `fzf-cdr`         | 最近使ったディレクトリへ移動する（ZLE ウィジェット） |
| `md-table`        | クリップボードの TSV を Markdown テーブルに変換する   |
| `zsh-cache-clear` | 初期化キャッシュを捨てて zsh を入れ直す              |

このディレクトリは `fpath` に入っており、`05-autoload.zsh` が `autoload -Uz` する。**関数を追加するときはファイルを 1 つ置くだけでよい**（`.zshrc` も loader も編集不要）。autoload なので呼ばれるまで読み込まれず、関数を増やしても起動時間は変わらない。

ZLE ウィジェットにするものだけ、`30-keybindings.zsh` で `zle -N` と `bindkey` を書く。

### プラグイン

`dot_config/sheldon/plugins.toml` の**定義順がそのまま source 順**になる。

| プラグイン                          | 役割                                            |
| ----------------------------------- | ----------------------------------------------- |
| `romkatv/zsh-defer`                 | 遅延ロード基盤（最初に読む）                    |
| `romkatv/powerlevel10k`             | プロンプトテーマ                                |
| `Aloxaf/fzf-tab`                    | Tab 補完を fzf のインタラクティブ選択に置換する |
| `zsh-users/zsh-autosuggestions`     | 履歴からの自動サジェスト（遅延）                |
| `zsh-users/zsh-syntax-highlighting` | シンタックスハイライト（**必ず最後**・遅延）    |

### キーバインド

| キー               | 動作                                                                    |
| ------------------ | ----------------------------------------------------------------------- |
| `Ctrl-R`           | atuin — 全文履歴検索。Enter は行に載せるだけで実行しない                |
| `Tab`              | fzf-tab — 補完候補を fzf で選択する。`**` + `Tab` は fzf 本来のパス補完 |
| `Ctrl-]`           | ghq のリポジトリへ移動する                                              |
| `Ctrl-U`           | 最近使ったディレクトリ（cdr）へ移動する                                 |
| `Ctrl-T` / `Alt-C` | fzf でファイル / ディレクトリを選ぶ                                     |
| `z <部分名>`       | zoxide — よく使うディレクトリへジャンプする（`zi` で対話選択）          |
| `wt switch <名前>` | worktrunk — worktree を切り替えて cd する（`-c` で作成）                |

### 起動時間

**120ms**（移行前は 640ms）。

`mise activate` や `sheldon source` の出力を `~/.cache/zsh/` にキャッシュしている。キャッシュはスタンプファイルの mtime で自動的に無効化される。手動で捨てるには `zsh-cache-clear`。

## ターミナル / エディタ

### zellij

**自動起動はしない。** 使うときに手動で起動する。

| コマンド | 動作                                                                  |
| -------- | --------------------------------------------------------------------- |
| `zj`     | 起動する（毎回新しいセッション）                                      |
| `zja`    | `main` セッションに再接続する（無ければ作成）。作業状態を残したいとき |

zellij のペインは長命な zsh プロセスで、起動時に一度だけ `.zshrc` を読み、あとは読み直さない。開いているペインに `.zshrc` の変更を反映するには `exec zsh` する。

### yazi

プラグインは `ya pkg` で管理する。`~/.config/yazi/plugins/` は **chezmoi の管理対象外**（`ya pkg` の deploy と衝突するため）。導入済みプラグインは `dot_config/yazi/package.toml` で追跡する。

詳細は [yazi の README](home/dot_config/yazi/README.md)。

### nvim

LazyVim ベース。設定は `home/dot_config/nvim/lua/` にあり、chezmoi が `~/.config/nvim` へ symlink する。

LazyVim の extras（言語ごとの LSP など）は本来 `:LazyExtras` で有効化するが、その状態は `lazyvim.json` に書かれ dotfiles の管理外になる。そのため extras は `lua/plugins/` の中で `{ import = "lazyvim.plugins.extras...." }` として宣言している。

| ファイル                    |                                                                            |
| --------------------------- | -------------------------------------------------------------------------- |
| `lua/plugins/lang.lua`      | 言語ごとの LSP / formatter / linter（Go, TS, Python, Terraform, Docker, …） |
| `lua/plugins/lsp.lua`       | LSP 全体の振る舞い（inlay hints / codelens / 診断表示）                     |
| `lua/plugins/editor.lua`    | 編集強化（inc-rename, dial, mini-surround, illuminate, …）                 |
| `lua/plugins/test-dap.lua`  | neotest / nvim-dap                                                          |

Neovim 本体は devbox global（`neovim@latest`）で管理する。更新は次の 2 つをセットで実行する（`update` はロックを書き換えるだけで、profile の symlink は `install` で張り替わる）。

```sh
devbox global update neovim
devbox global install
```

`editor.refactoring`（refactoring.nvim）は Neovim 0.12 以上が必要。

LSP 本体と CLI は mason が `~/.local/share/nvim/mason/` に入れる（初回は各ファイルタイプを開いたときに自動インストール）。ただし mise で宣言済みのものは二重管理を避ける（例: `gopls` は `mason = false`）。

### その他

- **ghostty** — ターミナルエミュレータ
- **aerospace** — タイル型ウィンドウマネージャ

## ドキュメント

|                                                                             |                                               |
| --------------------------------------------------------------------------- | --------------------------------------------- |
| [ADR 000001](docs/adr/000001-package-manager-unification-mise-vs-devbox.md) | パッケージ管理を mise / devbox に統一した理由 |
| [ADR 000002](docs/adr/000002-zsh-startup-and-chezmoi.md)                    | zsh の起動順序の修正と chezmoi への移行       |
| [devbox-setup.md](docs/devbox-setup.md)                                     | devbox global の導入と運用                    |
| [mise-migration.md](docs/mise-migration.md)                                 | brew から mise への移行手順                   |
| [brew-audit.md](docs/brew-audit.md)                                         | Homebrew の棚卸し                             |

## ライセンス

MIT
