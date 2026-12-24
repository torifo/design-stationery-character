---
name: design-stationery-character
description: "stationery brand landing-page design study — 'character' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'character'-style stationery brand site aesthetic. Make study a little fun, every day. stationery brandの「character」テーマLPのデザイン参照スキル。"
---

# design-stationery-character

A landing-page **design study** for a fictional **character**-theme stationery brand (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「character」テーマのstationery brand LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'character'-style stationery brand site — match its palette, typography and layout discipline.
- **JP:** 「character」系のstationery brandサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation. The whole page is one file:
- `index.html` — design tokens (`:root` custom properties) and layout in `<style>`, mascots as inline SVG (`<defs>` + `<use>`), vanilla JS at the end of `<body>`
- `spec.md` — requirements, design decisions, and the button / layout values (ボタンと配置の決まり)
- `DESIGN_LEARNINGS.md` — why it is built this way
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | POCO POCO |
| **Theme** | Character / Kawaii |
| **Target** | Elementary & middle-school students |
| **Live Site** | `design.stationery-character.riumu.net` |

### Design Concept
- **Color**: Pink `#FFB3C6` × yellow `#FFE566` × pastel blue `#A8DCEE` / green `#B8E6A8` on cream `#FFF8F3`, outlined in ink-grape `#3A2B3E`
- **Hot pink by role**: `#FF7BA1` decoration only / `#F33F73` text 24px and up / `#DC1E54` small text
- **Typography**: Zen Maru Gothic (500 / 700 / 900)
- **Aesthetic**: Rounded shapes, 3px ink outlines, sticker-style hard shadows, dotted borders
- **Buttons**: Pill stickers with a hard shadow, 16px or 14px text, at least 46px tall
- **Header**: One sticky row; below 720px the links pop out of a speech-bubble menu
- **Signature motion**: The like button — the heart squashes, rebounds and scatters sticker dots
- **UX**: 6 items with like buttons (3 columns, 2 on phones), 3 mascot profiles, news strip, yellow info card

### 概要
| | |
|---|---|
| **ブランド** | POCO POCO（ポコポコ）|
| **テーマ** | キャラクター・かわいい |
| **対象** | 小学生・中学生 |
| **公開URL** | `design.stationery-character.riumu.net` |

### デザインコンセプト
- **カラー**: ピンク × イエロー × パステル水色＆緑、地はクリーム、輪郭はインクグレープ
- **濃いピンクの使い分け**: `#FF7BA1` は飾りだけ、`#F33F73` は 24px 以上の文字、`#DC1E54` は小さい文字
- **フォント**: Zen Maru Gothic（500・700・900）
- **世界観**: 丸み・3px の太い輪郭・ステッカー風ハードシャドウ・点線枠
- **ボタン**: 影つきの丸い札。文字は 16px か 14px、高さはどちらも 46px 以上
- **頭の帯**: 1 行で上に貼り付く。720px 未満は、リンクがふきだしのメニューから弾んで出る
- **この店らしい動き**: 「いいね」。ハートがつぶれて伸び、シールの粒がはじける
- **UX**: 商品6点（3 列、スマホは 2 列）と「いいね」、3キャラ紹介、おしらせ、黄色の店情報カード

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS (single file, no build)
- Subtle CSS-only float animations on the mascots; JS only for the like buttons and closing the menu

## How to apply / 適用方法
1. Copy the `:root` block in `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy the `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, typeface and layout discipline described above, and the rules below.

## 流用するときの決まり / Rules when reusing
- **Only pressable pills get a shadow / 影つきの札だけが押せる**: decorative tags stay flat; a press sinks the sticker 2px into its shadow. 押せない札には影を付けない。押すと影の中へ 2px 沈む。
- **Never set text in `#FF7BA1` / 飾りのピンクを文字に使わない**: use `--pink-h` at 24px and up, `--pink-t` below that (`#C11A4A` on yellow or the pale-pink pressed state), and ink on the pink band. 24px 以上は `--pink-h`、小さい文字は `--pink-t`（黄色や薄いピンクの上は `#C11A4A`）、ピンクの帯の上は墨色にする。
- **Keep the tilted label on one line / 傾けた札は折り返さない**: size the headline from the viewport width, and wrap phrases in `.ph` (`inline-block`) so lines break between them. 字の大きさを画面の幅から決め、語のまとまりを `.ph` で包んで、その切れ目で折る。
- **Menu as a speech bubble / メニューはふきだし**: a `popover` whose `transform-origin` is the tip of its tail, under the button that opened it; wide screens show the same list inline. しっぽの先を支点に、押したボタンの下から弾ませる。広い画面では同じリストを横に並べる。
- **Huddle the mascots / なかまは寄せ合う**: let the outlines overlap slightly instead of scattering them, and draw each one once in `<defs>`. 散らさず輪郭を少し重ね、絵は `<defs>` に 1 回だけ描いて使い回す。
- **One burst only / はじける動きは 1 か所**: keep it on the like button; everything else only floats, lifts or sinks, and all of it stops under `prefers-reduced-motion`. ほかは浮く・沈むだけにし、動きを減らす設定では全部止める。

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
