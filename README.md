# 46-typing-race-jp

日本語タイピングレース（短文・中文・長文の3難易度・ローマ字入力・WPM/正確率測定）

## 機能
- 内蔵日本語例文 18 種（ひらがな・漢字混在）からランダム選択
- 難易度3段階（短文10/中文5/長文3）
- リアルタイム照合: 正解は緑ハイライト、現在カーソルは黄点滅、ミスは赤+shake
- WPM(5文字=1word換算)、正確率、経過時間、進捗をリアルタイム表示
- ゴール時に結果モーダル（WPM/時間/正確率/文字数）
- 難易度別ベスト WPM を localStorage 保存（自己ベスト更新時に祝福表示）

## スコア
- F=10 N=6 V=7 FUN=9 R=1 / 総合=9.2
- カテゴリ: A:workplace（遊び）

## a11y
- aria-label: 14 箇所（難易度ボタン×3、難易度 region、例文 region、入力欄、ボタン×3、modal、難易度 radiogroup、ベスト記録 region 等）
- role="radiogroup" / role="radio" / aria-checked / aria-live="polite" / role="dialog" aria-modal
- キーボード操作: Tab で全要素到達可、Esc で結果モーダル閉じ→次のお題

## ビジュアル
- スピード感のあるブルー（cyan→sky→azure）グラデ背景
- 正解一致時 緑 pulse / ミス時 赤 shake
- WPM 結果は amber glow text-shadow

## localStorage keys
- `typing-race-jp:best` — 難易度ごとの { wpm, acc, at } を保存

## セキュリティ
- escapeHtml() 経由で innerHTML に挿入（例文文字スパン構築のみ）
- 外部依存: Tailwind CDN のみ
- 倫理ガード: 例文は日常会話のみ・商標/詐欺/海賊/暴力 NG

## 通番
#46 / アプリ工場 2026-05-27 cycle3
