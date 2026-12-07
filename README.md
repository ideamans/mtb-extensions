# mtb-extensions

[mtb](https://github.com/ideamans/mtb)（Movable Type Builder CLI）の**公式の拡張のカタログ**です。
mtb は最初からこのカタログを `ideamans` として登録しています。

```bash
mtb extensions search            # 入れられる拡張
mtb extensions install mtb-pro   # 入れる
mtb extensions update --all      # 新しくする
```

## Claude Code のプラグイン（マーケットプレイス `mtbcli`）

同じリポジトリが、mtb の Claude Code のプラグインのマーケットプレイスも兼ねています（`.claude-plugin/marketplace.json`）。

```
/plugin marketplace add ideamans/mtb-extensions
/plugin install mtb@mtbcli
/plugin install mtb-pro@mtbcli      # mtb Pro を使うとき（コマンドの実行にはライセンスが要る）
```

| プラグイン | 中身の場所 |
| --- | --- |
| `mtb` | `ideamans/mtb` の `plugins/mtb` |
| `mtb-pro` | `ideamans/mtb-plugin-pro` の `plugins/mtb-pro` |

中身は置かず、各リポジトリの既定のブランチから取ってきます（版はそれぞれの `plugin.json`）。
説明・キーワードは各 `plugin.json` から写しているので、そちらを変えたらここも揃えます。
`mtb` は当面 `ideamans/claude-public-plugins`（`mtb@ideamans-plugins`）にも載せたままにします（二重配信）。

## 形

根の `mtb-catalog.json` だけがカタログです。拡張の中身はここに置かず、どこから取ってくるか（`source`）を書きます。

| 項目 | 中身 |
| --- | --- |
| `name` | 拡張の名前（`mtb-extension.json` の `name` と同じ） |
| `version` | 版（`mtb extensions update` が比べる） |
| `description`・`descriptionJa` | 一覧に出る説明 |
| `source.git`・`ref`・`commit` | 拡張のリポジトリ・タグ・コミット（**取ってきた中身のコミットと突き合わせ、違えば入れない**） |
| `source.path` | このリポジトリの中のディレクトリ（`git` の代わり） |
| `license` | 要るライセンスの製品 ID（有料の拡張。価格や試用は id.mtbcli.com が正） |

自前のカタログも同じ形で作れます（`mtb extensions catalog add <owner/repo>`。private でも可）。

## 版を上げるとき

拡張のリポジトリでタグを打ってから、ここの `version`・`ref`・`commit` を3つそろえて直します。
`commit` は `git rev-parse <タグ>^{commit}`。CI が `mtb extensions install` で実際に入れて確かめます。
This catalog lists commercial extensions too; each extension has its own license.
