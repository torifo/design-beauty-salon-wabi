---
name: design-beauty-salon-wabi
description: "beauty salon landing-page design study — 'wabi' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'wabi'-style beauty salon site aesthetic. beauty salonの「wabi」テーマLPのデザイン参照スキル。"
---

# design-beauty-salon-wabi

A landing-page **design study** for a fictional **wabi**-theme beauty salon (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「wabi」テーマのbeauty salon LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'wabi'-style beauty salon site — match its palette, typography and layout discipline.
- **JP:** 「wabi」系のbeauty salonサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, design tokens (`:root` custom properties in `<style>`), layout and vanilla JS (`<script>` at the end) / 1 枚に全部入り（変数と CSS は `<style>`、JS は末尾の `<script>`）
- `spec.md` — decisions, measured values and the photo list / 決めたこと・値・写真の一覧
- `DESIGN_LEARNINGS.md` — what to carry over to the next site / 次に効く学び
- `README.md` — brand context and series links / 店の背景とシリーズの案内

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### 概要
架空の総合美容サロン「椿 TSUBAKI」。ヘッドスパ・髪施術・着付け・ヘアセット の 4 領域を「**整いの儀**」として束ね、Aman Spa の retreat 表現と、星のや・界の季節季語の語り口を、茶室の所作と床の間の余白支配で接続する。

煌びやかなネオン・煽り CTA・派手な配色は使わない。墨と鶸萌黄と生成りで、首筋・髪・手・道具・椿のマクロ写真だけで、「鎮まる」第一印象を構築する。

---

### デザイン要点
| 項目 | 採用 |
|---|---|
| 配色（線と面） | 墨 `#1a1614` × 鶸萌黄 `#7a8c5e` × 生成り `#ebe2d2` × 銀朱 `#a85e4a` × 利休鼠 `#888573` |
| 配色（文字） | 同じ色相で濃くした `--hiwa-ji` `#566644`・`--shu-ji` `#8a4838`・`--rikyu-ji` `#5f5d50`。墨の地の朱は `--shu-akari` `#c38777` |
| 主見出し書体 | Shippori Mincho B1 400（1000px 以上は縦組み・writing-mode: vertical-rl） |
| 副見出し書体 | Yuji Syuku（手書きの気配を残す明朝） |
| 本文書体 | Noto Sans JP 400、ラテンの添え書きは Inter 400 |
| 章番号 | 壹／貳／參／肆／伍／陸／漆（利休鼠、真下に罫線一本） |
| 季語バッジ | 二十四節気・七十二候を頭の帯に常時表示（例：立夏 蛙始鳴）。開いた日の日付（日本時間）に合わせて変わり、スクリプトが動かないときは「四季 折々」。広い画面は右端の札、狭い画面は店名の下 |
| 店主印 | 朱の四角に「椿」一文字、`transform: rotate(-6deg)`。最初の画面では「ご予約を承ります」を添えて予約へつなぐ |
| ボタン | 標準は文字 16px・高さ 52px、小は 14px・46px。太さ 400、角丸 2px の 1 種類 |
| 頭の帯とメニュー | 一段（68px、1000px 以上は 76px）。1000px 未満は「メニュー」から、桟で区切った障子が右から引かれて開く |
| アニメ | 障子の光のような fade と 1.1s の fadeup。押せるものは 0.3 秒ほどで応え、押すと 0.1 秒で沈む。視差スクロール禁止 |
| その店らしい動き | 予約のボタンを押した所から、墨の地に水の輪が三つ広がる（1 か所だけ） |
| 写真 | 顔禁。後ろ姿・首筋・髪・手・道具・椿・障子・水・和ろうそく・庭・月。目で見て説明文に合うものだけ |
| アクセシビリティ | 文字は地に 4.5:1 以上、押す場所は 44px 以上、`prefers-reduced-motion` 対応、focus-visible は深い鶸萌黄の枠線（墨の地では生成り） |

---

## How to apply / 適用方法
1. Reuse the `:root` custom properties at the top of `<style>` in `index.html` (color / type / spacing tokens) as the design-system base. / `index.html` の `<style>` 冒頭の `:root` を土台にする。
2. Copy the `index.html` layout as the starting structure, then swap brand name, content and photos. / 組み立てを写し、店名・文・写真を入れ替える。
3. Keep the palette, font pairing and layout discipline described above. / 配色・書体・配置の規律は上の表のまま使う。

## 流用するときの決まり / Rules when reusing
- **見出しは字数から大きさを決める。** いちばん長い一行が入る `cqi` を逆算し（12 字なら `7.2cqi`）、語のまとまりを `.ph` で包む。中黒で終わる行を作らない。 / Size headings from their character count (`cqi`), wrap phrases in `.ph`, and never end a line on a middle dot.
- **淡い 5 色は線と面だけ。** 文字には濃くした `--*-ji`、墨の地には `--shu-akari` を使う。 / Keep the five pale colours for lines and fills; set text in the darker `--*-ji` variants.
- **メニューは障子。** `popover` の升目 2 列を右から引き、いちばん大事な行き先を下の腰板に置く。 / The mobile menu is a shoji panel: a two-column `popover` grid sliding in from the right, with the key destination on the bottom board.
- **印象に残す動きは 1 か所だけ。** 予約のボタンから水の輪を広げ、一覧や見出しには足さない。 / One signature motion only: water rings from the booking button, nowhere else.
- **写真は目で見て選ぶ。** 見出しと説明文に合うものだけを使い、顔と読める英字は切り抜きで外す。地に敷く写真は、小さい文字の手前で消す。 / Look at every photo before using it; crop out faces and legible lettering, and fade backdrops out before small text begins.
- **やってはいけないこと：** 飾りの縦線を文の下に通す、最初の画面に塗りのボタンを置く、「今すぐ」のような煽り、カルーセルと視差スクロール。 / Don't: run decorative lines under text, put a filled button in the first view, use pushy copy, carousels or parallax.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
