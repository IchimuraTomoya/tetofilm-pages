# tetofilm-pages（GitHub Pages 用サイト原稿）

9アプリ共通の公開ページ（プライバシーポリシー／サポート／特商法／削除窓口）の原稿。
2026-11-28 に Muse が各プロジェクトの PRIVACY_POLICY.md ドラフトから作成。

## プレースホルダ

- `{{NAME}}` = 提供者名（本名。提供者名・責任者名・著作権者で統一）
- `{{EMAIL}}` = サポートメール（仕事用 Gmail）

公開前に両方を実値へ置換すること。制定日・最終更新日は 2026年11月28日 で記入済み。

## 構成

- `index.html` トップ（アプリ別ポリシーへのリンク）
- `support.html` サポートページ（App Store Connect のサポートURL用）
- `tokushoho.html` 特定商取引法に基づく表記（住所・電話は「請求があった場合に遅滞なく開示」方式）
- `delete-account.html` アカウント・データ削除の案内（ヒビノワ用。Play の削除URL欄に使う）
- `privacy/*.html` アプリ別プライバシーポリシー（7本分。ニヅクリ／メグリチョウはリリース準備時に追加）

## 公開手順

1. プレースホルダを置換
2. GitHub（IchimuraTomoya）に公開リポジトリを作成し、このフォルダの中身を push
3. リポジトリの Settings → Pages で公開を有効化
4. 発行された URL を各アプリの STORE_LISTING.md と、アプリ内の `kPrivacyPolicyUrl` 等に設定
