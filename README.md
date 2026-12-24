# ff14-craft.com トップページ

FF14 クラフト支援ツール（非公式）のトップページ・サイトマップ・robots.txt です。

**公開ページ：** https://ff14-craft.com/

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | トップページ（ツールのカード一覧） |
| `sitemap.xml` | 検索エンジン向けのページ一覧 |
| `robots.txt` | 検索エンジン向けの案内（サイトマップの場所） |

`main` ブランチにpushすると、GitHub Actions が VPS の `/var/www/` に上の3つ（と `assets/` フォルダがあればそれも）を送ります。各ツールのフォルダは変更・削除しません。

## 新しいツールを追加するとき

1. ツールのリポジトリを `ff14-〇〇` という名前で作る（URLは `https://ff14-craft.com/〇〇/` になる）
2. ツールのリポジトリに `.github/workflows/deploy.yml`（既存ツールと同じもの）と、Secrets 3つ（`DEPLOY_HOST`・`DEPLOY_KNOWN_HOSTS`・`DEPLOY_KEY`）を設定する。`DEPLOY_KEY` はツールごとに新しく作る
3. ツールのリポジトリに `ogp.png`（1200×630）を置く
4. このリポジトリで、次の2か所を追加して push する
   - `index.html` の `<div class="tools">` の中に、カード（`<a class="tool" ...>` 〜 `</a>`）を1つ追加
   - `sitemap.xml` に `<url><loc>https://ff14-craft.com/〇〇/</loc></url>` を1行追加

Claude Code には、たとえば次のように頼めます。

> `〇〇` という新しいツールを追加した。index.html にカードを、sitemap.xml にURLを追加して。説明文は `../ff14-〇〇/index.html` の description を参考にして

カードとサイトマップのURLがそろっていないと、Actions の実行結果に注意（warning）が表示されます。
