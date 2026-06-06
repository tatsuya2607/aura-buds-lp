# CLAUDE.md — Aura Buds LP

このファイルは Claude Code がプロジェクトの文脈・規約を把握するためのものです。Claude Design で作ったLPを持ち込み、Claude Code 上で仕上げ・最適化・デプロイします。

## プロジェクト概要

- **何**：架空のワイヤレスイヤホン「Aura Buds」のApple系モダンLP（1ページ・日本語）
- **目的**：フリーランスLP制作のポートフォリオ「見せ球」。本番URLを取って実績化する
- **由来**：Claude Design で初版を生成 → このリポジトリに取り込んで調整

## 最終ゴール

1. レスポンシブ・表示速度・アニメを仕上げる
2. 本番デプロイして公開URLを取る
3. ポートフォリオ／ブログ記事の素材にする

## 実装状況

### 完了
- **Hero の製品回転**：当初は CSS `@keyframes` での2D回転を想定していたが、平面画像の回転が不自然だったため、**実写風の回転動画（`videos/hero.mp4`）に置き換え**て解決。ウォーターマークは ffmpeg `delogo` で除去、矩形の輪郭は `mask-image`（左右上下フェード）＋ `aspect-ratio` で黒背景に溶かしている。**1回だけ再生して停止**（`loop` なし）。
- **Engineering セクションの動画化**：分解ビュー動画（`videos/engineering.mp4`）に差し替え。`delogo` でウォーターマーク除去、1080×1080・CRF23・音声なし。**1回再生で停止**（`loop` なし）。
- **Lifestyle セクション（`#life`）追加**：全面動画（`videos/lifestyle.mp4`）。こちらは**ループ再生**。
- **ノイズキャンセリング／空間オーディオ演出**：`#audio` の波形 SVG を JS（rAF）でライブな音波として常時アニメーション。オフスクリーン／`prefers-reduced-motion` で停止。
- **各セクション画像の調整**：Specs（`case.png`）・Design（`design.png`、黒背景を `lumakey` でライト背景化）・CTA 背景（`cta-buy.png`、明るさ補正）など。
- **フッター整理**：上部の `.foot-lede` ブロックを削除。

### 残タスク
1. **和文の改行（禁則処理）**：単語の途中で改行される箇所を直す。見出し・本文に `word-break: keep-all;` を適用し、折り返し位置は `<wbr>` か手動 `<br>` で制御。
2. **スペックの「100% 装着検知」の見直し**：「100%」は意味が通りにくい。数値が似合う項目に差し替えるか、装着検知は「自動」等の非数値表現にする。
3. **仕上げ**：スクロール連動フェードイン／ノイキャン粒子演出を実機確認。画像の WebP 化＋遅延読み込み、`prefers-reduced-motion` 対応の総点検。
4. **本番デプロイ**：Vercel または Cloudflare Pages で公開URLを取得。

## 技術スタック

> Claude Design の出力形態に合わせて確定する。未確定の項目は実装後にこのファイルを更新すること。

- 構成：静的HTML/CSS/JS（単一の `index.html`、ビルド不要）。必要なら Next.js (App Router) へ移行
- アニメーション：**スクロール連動系は GSAP (ScrollTrigger) に統一**（CDN: jsdelivr gsap@3.12.5）。Framer Motion は不採用（React依存を避け、静的サイトの軽量さを優先）。粒子フィールド／カウントアップ／音波 SVG は素のCanvas/CSS/JSのまま（ライブラリではないため共存可）
- 製品ビジュアル：Hero・Engineering は**動画**（`<video autoplay muted playsinline>`、`loop` なしで1回再生）、Lifestyle は全面動画でループ。各動画に `poster` のフォールバック画像を設定し、`prefers-reduced-motion` 時は自動再生を抑止
- メディア加工：**ffmpeg**（`imageio-ffmpeg` 同梱バイナリ）で実施。ウォーターマーク除去は `delogo`（補間。`drawbox` の黒塗りは非純黒背景で跡が残るため不可）、背景キーイングは `lumakey`、リサイズは `scale=...:flags=lanczos`。`-crf` / `-preset slow` / `-movflags +faststart` / `-an` を基本に
- ⚠️ **ffmpeg の落とし穴**：Windows は大文字小文字を区別しないため、入力と出力を同名（例 `ENGINEERING.mp4` → `engineering.mp4`）にすると**同一ファイル扱いで入力を破壊**する。入力と出力は必ず別名にする（ソースは `source/` に退避してから処理）
- デプロイ先：Vercel または Cloudflare Pages
- 開発環境：Windows + Cursor + Git Bash（ローカル確認は `python -m http.server 8123 --bind 127.0.0.1`）

## デザイントークン（厳守）

LP全体でこの値から外れないこと。新しい色・フォントを勝手に増やさない。

### カラー
- ベース（ダーク）：`#000000` / `#0A0A0A`
- ベース（ライト）：`#FAFAFA` / `#F5F5F7`
- テキスト：白 `#FFFFFF` ↔ ダークグレー `#1D1D1F`
- アクセント：`#7B8CFF`（青紫・1色のみ。ボタン／リンク／強調／グロー）

### フォント
- 欧文：Inter（見出し bold〜semibold、本文 regular）
- 和文：Noto Sans JP（見出し medium、本文 light）
- 見出し：大きく・字間タイト。本文：行間ゆったり

### レイアウト原則
- ダーク↔ライトのセクションを交互に
- 余白を大きく取る（Apple系の肝）
- セクションは縦に積む1カラム中心

## セクション構成（9つ）

`index.html` 内の `id` 順：

1. Hero（`#hero`・ダーク・回転動画）／2. デザイン（`#design`・ライト）／3. ノイズキャンセリング（`#nc`・ダーク・山場）／4. 空間オーディオ（`#audio`・ダーク・音波SVG）／5. スペック（`#specs`・ライト）／6. カラー（`#colors`・ライト）／7. 技術詳細／Engineering（`#tech`・ダーク・分解動画）／8. Lifestyle（`#life`・ダーク・全面動画）／9. CTA＋フッター（`#cta`・ダーク）

## フォルダ構成

- `index.html` — 唯一の成果物（HTML/CSS/JS インライン）
- `assets/` — **本番で参照する画像のみ**（hero/design/case/colors/cta-buy/lifestyle ＋ 各動画の poster）。ここは増やしすぎない
- `videos/` — **本番で配信する動画のみ**（`hero.mp4` / `engineering.mp4` / `lifestyle.mp4`）
- `source/` — 再加工用の**生素材**（AI生成の元動画・元画像）。本番では参照しない。整理対象だが削除はしない
- `design_pkg/` — Claude Design の初版エクスポート一式（オリジナル画像・初版HTML・スクショ）。**初版バックアップなので触らない**

## コピー・ブランドボイス

- トーン：ミニマル・上品・大人向け。短く言い切る
- コンセプト：あなたの周りを、静寂と音で満たす
- 既存コピーを言い換えるときも、この簡潔さと世界観を保つ

## 実装規約

- **画像**：必ず WebP に変換し、`loading="lazy"`（Heroは除く）。各画像に意味のある `alt` を入れる
- **和文タイポ（禁則処理）**：単語の途中で改行しない。見出し・本文に `word-break: keep-all;` を適用し、折り返し位置は `<wbr>` か手動 `<br>` で制御する。これはApple系LPの品質の肝
- **アニメーション**：イージングは ease-out 基調でゆっくり滑らか。動きは控えめ・上品に。スクロール連動系は GSAP に統一し混在させない
- **Hero画像の連続回転**：Z軸まわりにゆっくり360°ループ。CSS `@keyframes` + `animation: spin 20s linear infinite`。`linear` 必須、`will-change: transform`、ホバーで `animation-play-state: paused`（任意）、`prefers-reduced-motion` で停止。これは「動きは控えめ」規約の**例外ではなく、低速・linear で上品さを保ったまま成立させる意図的な見せ球モーション**。過剰な装飾とは見なさないが、速くしすぎない・複雑にしすぎないこと
- **ノイズキャンセリング演出**：スクロール連動で背景の粒子が消える演出を入れる（このページの見せ場）
- **数字**：スペックの数値は画面内に入ったらカウントアップ
- **レスポンシブ**：スマホ → タブレット → PC の順で確認。ブレークポイントを乱立させない
- **アクセシビリティ**：`prefers-reduced-motion` を尊重し、その場合アニメを抑制（Hero回転も停止）
- **パフォーマンス**：不要なライブラリを入れない。Lighthouse のスコアを意識する

## やってほしいこと / 避けること

- ✅ 既存のトークン・構成を尊重して調整する
- ✅ 変更理由を簡潔に説明する
- ✅ Hero画像の連続回転は意図的な「見せ球」モーション。低速・linear・単純な回転で、上品さを保ったまま実装する
- ❌ 色やフォントを勝手に増やす
- ❌ デザイントークンを無視した実装

## コマンド

> スタック確定後に記入する。

```bash
# dev:    （例）npm run dev
# build:  （例）npm run build
# deploy: （例）vercel --prod
```