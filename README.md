# PortfolioExample_WorX_ENGINEER-CLASS
# PC負荷診断アプリ

## アプリ概要
Next.js（TypeScript）、Supabase、Gemini APIを用いたPC負荷診断・改善提案アプリです。（※現在、要件定義・設計完了段階）  
Web会議（Google Meet）やプログラミング学習中にPCの動作が重くなった際、CPU・メモリ使用率、使用ブラウザ、現在の作業状況を入力することで、AIが負荷の根本原因を特定し、優先度付きの具体的な改善アクションを提案します。また、診断結果を履歴として保存し、設定変更前後のスコア推移や改善効果を振り返ることができます。

## 使用技術（予定）
- フロントエンド：Next.js（App Router）、TypeScript、React
- バックエンド：Next.js（Route Handlers）、TypeScript
- データベース・認証：Supabase（PostgreSQL / Supabase Auth / RLS）
- 外部API：Gemini API（構造化出力による負荷原因・改善アクション生成）
- デプロイ：Vercel
- バージョン管理：Git、GitHub
- テスト・デバッグ：DevTools（Chrome）
- CI/CD：GitHub Actions（ESLint）

## 設計ドキュメント
[要件定義・基本設計・詳細設計の一覧_Googleスプレッドシート](https://docs.google.com/spreadsheets/d/1UK1xbUpB9iKB24cBszy2PZOMmNWDbMZnBPlEhk8AK5o/edit?usp=sharing)

詳細設計時のワイヤーフレーム、ER図、ワークフロー図の画像は `docs` ディレクトリに格納しています。（[こちらからアクセス](./docs)）

## 機能一覧（設計済み）
- ユーザー登録・ログイン・ログアウト機能
  - メールアドレスとパスワードによる新規アカウント作成・認証（Supabase Auth）
  - 未ログイン（ゲスト）状態での診断実行対応
- PC負荷診断・AI分析機能
  - CPU使用率、メモリ使用率、使用ブラウザ、現在の作業状況（Web会議・作業内容等）の4項目の入力・バリデーション
  - Gemini APIを用いた負荷スコア・判定レベル・原因（3件）・改善アクション（対処手順付き3件）の一括生成
- 改善提案の表示・アコーディオン制御機能
  - AIが生成した改善アクションの優先度順リスト表示およびクリックによる対処手順の開閉
- 診断結果の保存・履歴閲覧・サマリー集計機能
  - ログインユーザーの診断データ（入力値・スコア・AI分析結果）のDB保存
  - 過去の診断履歴一覧、詳細表示、および総診断回数・平均スコア・前回比・推移グラフの集計表示
  - Row Level Security（RLS）による本人のデータのみ閲覧可能なアクセス制御


