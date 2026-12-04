# つむぎ工務店デモ（Cloudflare Pages公開用）

既存のデモサイト（工務店ホームページ見本）を、そのまま無料公開方式に転用したもの。
中身は元のデモと同一（CM動画つき）。画像はindex.html内に埋め込み済み、動画だけ assets/ に分離してある。

## 構成
- index.html … サイト本体（1ページ）
- assets/tsumugi-cm-10s.mp4 … 10秒CM動画

## 公開方法A：Cloudflare Pagesへ直接アップロード（最速・GitHub不要）
1. Cloudflareにログイン → Workers & Pages → 作成 → Pages → ファイルをアップロード
2. プロジェクト名を決める（例：tsumugi-demo）
3. このフォルダのZIP（tsumugi-cloudflare-site.zip）をアップロード
4. デプロイ完了 → https://プロジェクト名.pages.dev で公開される

## 公開方法B：GitHub経由（本番運用はこちらが本命）
1. GitHubで新しいリポジトリを作成（例：tsumugi-site）
2. このフォルダの中身（index.html と assets/）をアップロードしてコミット
3. Cloudflare → Workers & Pages → 作成 → Pages → Gitに接続 → そのリポジトリを選ぶ
4. ビルド設定：フレームワーク「なし」／ビルドコマンド空欄／出力ディレクトリ「/」
5. デプロイ完了。以後はGitHubにファイルをpushするたびに自動で再公開される
6. 独自ドメインは Pages の「カスタムドメイン」から追加（ドメイン代のみ年1,500円前後）

## 注意
- つむぎ工務店は架空の作例デモ。実在の会社の実績として見せないこと
- お問い合わせフォームはデモ仕様（送信機能なし）。実案件ではフォーム送信先の設定が別途必要
