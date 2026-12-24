[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# POCO POCO — design-stationery-character

> **"Make study a little fun, every day."**

A design study of a simple, student-targeted stationery shop, executed under the **character** theme — featuring three original mascots (Shizuku / Mame / Fuku-chan).

## Overview

| | |
|---|---|
| **Brand** | POCO POCO |
| **Theme** | Character / Kawaii |
| **Target** | Elementary & middle-school students |
| **Live Site** | [design.stationery-character.riumu.net](https://design.stationery-character.riumu.net/) |

## Design Concept

- **Color**: Pink `#FFB3C6` × yellow `#FFE566` × pastel blue `#A8DCEE` / green `#B8E6A8` on cream `#FFF8F3`, outlined in ink-grape `#3A2B3E`
- **Hot pink by role**: `#FF7BA1` decoration only / `#F33F73` text 24px and up / `#DC1E54` small text
- **Typography**: Zen Maru Gothic (500 / 700 / 900)
- **Aesthetic**: Rounded shapes, 3px ink outlines, sticker-style hard shadows, dotted borders
- **Buttons**: Pill stickers with a hard shadow, 16px or 14px text, at least 46px tall
- **Header**: One sticky row; below 720px the links pop out of a speech-bubble menu
- **Signature motion**: The like button — the heart squashes, rebounds and scatters sticker dots
- **UX**: 6 items with like buttons (3 columns, 2 on phones), 3 mascot profiles, news strip, yellow info card

## Tech

- Pure HTML + CSS Custom Properties + Vanilla JS
- Subtle CSS-only float animations on the mascots; JS only for the like buttons and closing the menu

## Spec

See [spec.md](./spec.md) and [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md).

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-stationery-character
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-stationery-character
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-stationery-character`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

stationery study — 1 of 4. Navigator: [design showroom](https://design-showroom.riumu.net/)

---

<a id="japanese"></a>

# POCO POCO — design-stationery-character（日本語）

> **「毎日のお勉強を、ちょっとたのしく。」**

シンプルな学生向け文房具サイトの研究、**キャラクター**テーマで実装した架空店舗です。オリジナル3キャラ（しずく・まめ・ふくちゃん）を擁し、小〜中学生のお勉強グッズを扱います。

## 概要

| | |
|---|---|
| **ブランド** | POCO POCO（ポコポコ）|
| **テーマ** | キャラクター・かわいい |
| **対象** | 小学生・中学生 |
| **公開URL** | [design.stationery-character.riumu.net](https://design.stationery-character.riumu.net/) |

## デザインコンセプト

- **カラー**: ピンク × イエロー × パステル水色＆緑、地はクリーム、輪郭はインクグレープ
- **濃いピンクの使い分け**: `#FF7BA1` は飾りだけ、`#F33F73` は 24px 以上の文字、`#DC1E54` は小さい文字
- **フォント**: Zen Maru Gothic（500・700・900）
- **世界観**: 丸み・3px の太い輪郭・ステッカー風ハードシャドウ・点線枠
- **ボタン**: 影つきの丸い札。文字は 16px か 14px、高さはどちらも 46px 以上
- **頭の帯**: 1 行で上に貼り付く。720px 未満は、リンクがふきだしのメニューから弾んで出る
- **この店らしい動き**: 「いいね」。ハートがつぶれて伸び、シールの粒がはじける
- **UX**: 商品6点（3 列、スマホは 2 列）と「いいね」、3キャラ紹介、おしらせ、黄色の店情報カード

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS
- キャラクターのふんわり浮遊は CSS のみ。JS は「いいね」とメニューを閉じる所だけ

## 仕様書

詳細は [spec.md](./spec.md)、設計判断は [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md) に。

## シリーズ

文房具デザイン研究シリーズ4作のうち1作。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)
