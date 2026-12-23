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

- **Color**: Pink `#FFB3C6` × yellow `#FFE566` × pastel blue / green × ink-grape `#3A2B3E`
- **Typography**: Zen Maru Gothic + M PLUS Rounded 1c
- **Aesthetic**: Rounded shapes, sticker-style hard shadows, dotted borders
- **UX**: 6 items, 3 mascot profiles, news strip, yellow info card

## Tech

- Pure HTML + CSS Custom Properties + Vanilla JS
- Subtle CSS-only float animations on the mascots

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
| **テーマ** | キャラクター ・ かわいい |
| **対象** | 小学生・中学生 |
| **公開URL** | [design.stationery-character.riumu.net](https://design.stationery-character.riumu.net/) |

## デザインコンセプト

- **カラー**: ピンク × イエロー × パステル水色＆緑 × インクグレープ
- **フォント**: Zen Maru Gothic + M PLUS Rounded 1c
- **世界観**: 丸み ・ ステッカー風ハードシャドウ ・ 点線枠
- **UX**: 商品6点、3キャラ紹介、お知らせ、黄色の店情報カード

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS
- CSS のみで実装した、キャラクターのふんわり浮遊アニメ

## 仕様書

詳細は [spec.md](./spec.md)、設計判断は [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md) に。

## シリーズ

文房具デザイン研究シリーズ4作のうち1作。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)
