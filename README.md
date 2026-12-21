# HAR Analyzer

[English README](README.en.md)

HARファイルを読み込んで、どのリクエストが遅いか一目で見るブラウザ完結型ツール。
登録不要・無料・データは端末の中だけ（外部送信なし）。

差は**マスキング済みで人に渡せる**こと。Authorization / Cookieなどの機密ヘッダーは初期値で隠れるので、バグ報告のスクリーンショットにセッショントークンが写り込みません。インストールも不要で、HARファイル自体も端末の外に出ません。

**▶ 使う: https://kurimob-cmd.github.io/HARAnalyzer/**

## 使い方

1. ブラウザの開発者ツール → Networkタブ →「HARをエクスポート」で保存
2. このページに `.har` / `.json` ファイルをドロップ（貼り付けも可）
3. サンプルHARで試すこともできます（遅いAPI・500エラー入り）

## 機能

- 通信一覧＋Waterfall表示（Blocked / DNS / Connect / TLS / Send / Wait / Receive 内訳）
- サマリー: 件数・合計時間・平均・エラー数・転送量・最遅
- ステータス別 / ドメイン別集計、遅い順・大きい順 Top5
- 検索・フィルタ（URL / メソッド / ステータス / ドメイン）、並び替え
- リクエスト詳細（ヘッダー・クエリ・ボディ・レスポンス）
- curlコマンド生成・コピー
- 機密ヘッダー（Authorization / Cookie / Set-Cookie / X-Api-Key）のマスキング切替（初期値: 隠す）
- CSV / JSONエクスポート（フィルタ結果）
- 日本語 / English 切替

## 開発者ツールシリーズ

- [Log Detective](https://kurimob-cmd.github.io/LogDetective/) — 複数ログを1本の時間軸に統合
- Interceptlet / CurlLet — ブックマークレット

単一 `index.html`、ビルド不要。GitHub Pagesでそのまま公開できます。
