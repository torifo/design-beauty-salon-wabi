# 椿 TSUBAKI — beauty-salon/wabi Spec

**Status:** Draft
**Author:** torifo
**Created:** 2026-05-25
**Updated:** 2026-12-23

---

## 1. Overview

### Problem Statement
日本の高級美容サロンは「華やか・煌びやか・最先端」を競うあまり、和の素養に近い顧客が本来求めている「鎮まる時間」「儀式としての美の所作」が表現の俎上に乗らない。茶室の所作・水音・湯気・墨の匂いを延長線として美容空間を捉え、頭髪・頭皮・着付け・髪結いを一連の「整いの儀」として提示するサイトの例が、特に Web 上では極めて乏しい。煌びやかなネオン・煽り CTA・派手な配色は、和の客の所作と相容れない。

### Goal
架空の総合美容サロン「椿 TSUBAKI」を、**茶室の延長線にある美容空間**として実装する。ヘッドスパ・髪施術・着付け・ヘアセットの 4 領域を「整いの儀」として束ね、Aman Spa の retreat 表現と、星のや・界の季節季語の語り口、日本古来の茶室・床の間の余白支配を接続する。墨・鶸萌黄・生成り・銀朱を主とし、縦組み明朝の主見出し、障子・水滴・銘木・椿・和ろうそくの素材写真で「鎮まる」第一印象を構築する。

### Non-Goals
- 煽り CTA（「今すぐ予約」「期間限定 30%OFF」など即時性訴求）
- 派手な配色（蛍光ピンク・ネオンゴールド・原色）と過剰な金属光沢の装飾
- ビフォーアフター写真によるダイエット・小顔・若返り訴求
- 顔写真の使用（顔は写さず、後ろ姿・首筋・髪・手・道具のみ）
- カート・オンライン決済・物販 EC
- 価格表のキャンペーン枠・ポップアップバナー・カウントダウン
- 自動再生動画・カルーセル・視差スクロール

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | 40代経営者の女性（茶道嗜む） | ヘッドスパと髪結いを「一つの儀」として通しで受けたい | 慌ただしさを断ち切る午後を持てる |
| US-02 | 30代結婚式列席の女性 | 着付け＋ヘアセットを式当日朝にお願いしたい | 移動や着替えの負担なく式に臨める |
| US-03 | 50代常客（隠れ家好み） | 個室・予約少数・静かな時間帯を選びたい | 人と顔を合わせず籠れる |
| US-04 | 20代日本舞踊の稽古生 | 黒髪を丁寧に梳く頭皮ケアを継続したい | 髷を結いやすい状態を保てる |

### Acceptance Criteria

**US-01:**
- WHEN ページを開いた THEN 縦組みの主題「整いの儀」が大型明朝で現れる
- WHEN 「品書き」セクションに到達した THEN ヘッドスパ → 髪 → 着付け → ヘアセットが「一連の儀」として図示されている

**US-02:**
- WHEN 「儀の段」で着付け＋ヘアセットの所要時間・持ち物・当日の流れが読める
- WHEN ご予約セクションに到達した THEN 「当日朝のお仕度」の特別枠があると分かる

**US-03:**
- WHEN 「閑室」（個室）案内に到達した THEN 部屋数・障子・畳・水屋の説明と写真がある
- WHEN 営業時間を見た THEN 早朝・深夜枠が「静かな時間」として用意されている

**US-04:**
- WHEN ヘッドスパの品書きを見た THEN 椿油・木櫛・湯通し・乾燥儀の手順が記載されている

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | ヒーローは縦組み明朝の主題「整いの儀」＋畳に落ちる障子の光の静止画 | P0 | writing-mode: vertical-rl。主題は写真の側（左）、説明文は写真の消えた和紙の地（右）に置く |
| FR-02 | 季語バッジ（現在の二十四節気・七十二候を上部に小さく表示） | P0 | 例：「立夏 蛙始鳴」。月替わりではなく候替わり。日付（日本時間）から太陽の黄経で出し、スクリプトが動かないときは「四季 折々」。広い画面は帯の右端、狭い画面は店名の下 |
| FR-03 | 品書き（メニュー）4 部：頭浴の儀／髪の儀／纏いの儀（着付け）／結いの儀（ヘアセット） | P0 | 各 3–5 項目、所要時間・お代を縦書き混じり |
| FR-04 | 「整いの順」を 受付 → 着替え → 頭浴 → 髪 → 結い → 茶 の 6 段で図示 | P0 | 罫線一本と中点で円の中心どうしを連結、横スクロールなし。狭い画面では左に円を並べた縦の一覧 |
| FR-05 | 茶室／個室（閑室）案内、4 室の名前と季の写真（椿の間／露地の間／苔の間／月の間） | P0 | 椿・庭を望む座敷・苔色の壁・月の写真。広い画面では四枚の襖のように並べる |
| FR-06 | 道具と材の章：椿油・木櫛・湯桶・墨・和ろうそく・水のマクロ写真と一言解説 | P1 | 顔は出さず、手と道具のみ |
| FR-07 | 結い手（スタッフ）3 名の後ろ姿／手元と短い随筆 | P1 | 肩書きは「結い手」「頭浴の手」「纏いの手」 |
| FR-08 | 店主の随筆「ひとひら」を 3 本（章番号 壹／貳／參） | P1 | 商業文ではなく随筆的トーン |
| FR-09 | お代（料金）は通常／会員／早暁・夜半 の 3 段、煽りや割引バナー無し | P0 | 表は中央寄せ、罫線一本 |
| FR-10 | ご予約・お問合せ（直接 CTA「予約はこちら」は使わず「ご予約を承ります」） | P0 | 電話・お問合せフォーム文言は丁寧体。押すと、すぐ上の「電話」「受付」の行へ送り、その行に線を伸ばす |
| FR-11 | 和ろうそくの灯りを模した極控えめなフッターアクセント（点滅でなく fade のみ） | P1 | prefers-reduced-motion で停止 |
| FR-12 | 1000px 未満で縦組み主見出しは横組みに畳む。品書きは 1 カラム化 | P0 | vertical-rl を解除し、リンクは「メニュー」に入れる |

---

## 4. Key Design Decisions

| Decision | Chosen | Rationale | Rejected |
|----------|--------|-----------|----------|
| 美学方向 | 茶室の延長線にある美容空間 | wabi-sabi を「装飾の無さ」ではなく「儀式の所作」として翻訳 | 旅館サイト的な観光寄り表現 |
| 主見出し書体 | Shippori Mincho B1（縦組み） | 細い縦画と余白で「鎮まり」を担保 | 太いゴシック（力みすぎる） |
| 副見出し書体 | Yuji Syuku | やや個性ある明朝で「手書きの気配」を残す | 標準的明朝のみ（個性が弱い） |
| 本文書体 | Noto Sans JP 400（ラテンの添え書きは Inter 400） | 静けさは字の細さではなく余白と字間で出し、生成りの地でも読める濃さを保つ | Light・Bold 多用 |
| 主見出し書字方向 | writing-mode: vertical-rl | 茶室の床の間・掛軸の語彙を採用 | 全横組み（和の所作が消える） |
| 配色 | 墨 #1a1614 × 鶸萌黄 #7a8c5e × 生成り #ebe2d2 × 銀朱 #a85e4a × 利休鼠 #888573 | 抹茶碗・茶室・椿の世界観を 5 色に絞る。この 5 色は線と面に使い、文字には同じ色相で濃くした別の変数を使う | 純黒・蛍光・原色 |
| 黒の温度 | 純黒ではなく墨色 #1a1614 | 印刷物の墨に近い温度感 | #000000（冷たすぎる） |
| アクセント | 銀朱（一輪の椿のような最小限の差し色） | 茶花としての椿の象徴を残す | 金箔ゴールド全面（成金的） |
| 写真トーン | 低彩度・自然光・障子越しの柔光 | 茶室の光線量に合わせる | スタジオ照明の高彩度 |
| 写真被写体 | 後ろ姿・首筋・髪・手・道具・椿・水・障子・和ろうそく・庭・月 | 顔を出さず気配で語る。中身を目で見て、見出しと説明文に合うものだけを使う | 笑顔のモデル正面写真、番号や題名だけで選んだ写真 |
| 季の表現 | 二十四節気・七十二候を常時上部に（広い画面は枠付きの札、狭い画面は店名の下の一行） | 季節と一体化させた星のや的語り口 | 季節無視の通年同一 |
| CTA トーン | 「ご予約を承ります」「お問合せ」「ご案内」 | 茶室への招きの言葉 | 「今すぐ申し込む」「無料体験！」 |
| アニメ | 入りは 1.1 秒の fadeup と障子の光のような slow fade。押せるものは 0.3 秒ほどで静かに応える | 「ととのう」までの間 | スライド・カルーセル・視差 |
| 装飾 | 罫線一本・中点・章番号（壹・貳・參・肆）・店主印（朱の四角） | 民藝・茶道の押印文化 | グラデ・シャドウ・派手ボタン |
| ナビ | 上に留まる一段の帯。店名＋細罫で区切ったリンク。1000px 未満は「メニュー」から、障子が右から引かれるように開く | 余白の支配を崩さず、長い頁のどこからでも行き先を選べる | メガメニュー |

---

## 5. Design System

### Color Palette

```css
:root {
  /* 墨・鶸萌黄・生成り・銀朱・利休鼠 */
  --sumi:       #1a1614;   /* 墨（主テキスト・主見出し） */
  --sumi-asa:   #2b2521;   /* 浅墨（副テキスト） */
  --hiwa:       #7a8c5e;   /* 鶸萌黄（会員の枠線） */
  --hiwa-fukai: #5a6b48;   /* 深鶸（挿絵の線・会員のボタンの地） */
  --kinari:     #ebe2d2;   /* 生成り（基盤背景） */
  --washi:      #f1ebde;   /* 和紙（セクション背景・浮上） */
  --shu:        #a85e4a;   /* 銀朱（店主印の枠・主ボタンの地） */
  --rikyu:      #888573;   /* 利休鼠（章番号・罫線） */
  --yuge:       #ffffff;   /* 湯気（塗りのボタンの文字） */

  /* 文字に使う色（生成り・和紙の地に 4.5:1 以上） */
  --hiwa-ji:    #566644;
  --shu-ji:     #8a4838;
  --rikyu-ji:   #5f5d50;
  --shu-akari:  #c38777;   /* 墨の地に載せる朱 */
}
```

### Typography

```css
:root {
  /* 書体 */
  --font-mei:    'Shippori Mincho B1', 'Hiragino Mincho ProN', 'Yu Mincho', serif;
  --font-shuku: 'Yuji Syuku', 'Shippori Mincho B1', serif;
  --font-honbun:'Noto Sans JP', 'Inter', system-ui, sans-serif;
  --font-latin: 'Inter', 'Helvetica Neue', sans-serif;

  /* 字組み */
  /* 本文の行間は 1.95、随筆は 2.1（茶室の呼吸） */
}

h1, h2, h3 {
  font-family: var(--font-mei);
  font-weight: 400;              /* Shippori Mincho B1 は 400 から */
  letter-spacing: .12em;         /* 明朝の縦画を活かす。見出しは .14–.2em */
}

/* 「頭浴・髪・着付け・結い。」の十二字が、どの幅でも一行に収まる */
.hero-body { container-type: inline-size; }
.hero h1   { font-size: clamp(1.3rem, 7.2cqi, 3.1rem); }

@media (min-width: 1000px) {
  .hero-tate { writing-mode: vertical-rl; text-orientation: mixed; }
}
```

### Rhythm & Lines

```css
:root {
  --head: 4.25rem;   /* 頭の帯の高さ。1000px 以上は 4.75rem */
  --ma:   4.5rem;    /* 節の上下の間隔。1000px 以上は 7rem */
  --pad:  max(clamp(1.25rem, 4vw, 3rem), calc(50% - 38.75rem));   /* 左右の余白。中身は 1240px まで */
  --ord:  3.2rem;    /* 章番号の幅。随筆の番号も同じ幅にそろえる */
  --rule: 1px solid rgba(26, 22, 20, .2);
}
```

### Motion

```css
/* 地の写真は障子の光のように 2.4 秒で現れる */
@keyframes shojiFade { from { opacity: 0; } }

/* 隠すのは JS が印（wait）を付けたあとだけ。JS が動かなくても読める */
.reveal      { transition: opacity 1.1s cubic-bezier(.2,.7,.2,1), translate 1.1s cubic-bezier(.2,.7,.2,1); }
.reveal.wait { opacity: 0; translate: 0 16px; transition: none; }

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after, ::backdrop { animation: none !important; transition-duration: .01ms !important; }
}
```

### Texture

```css
/* 和紙ノイズ（控えめに重ねる） */
body::before {
  content: "";
  position: fixed; inset: 0;
  background:
    url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg'><filter id='n'><feTurbulence baseFrequency='0.85'/></filter><rect width='100%' height='100%' filter='url(%23n)' opacity='0.6'/></svg>");
  opacity: 0.16;
  pointer-events: none;
}
```

### Components

- **店主印**: `border:1px solid var(--shu); border-radius:2px; transform: rotate(-6deg);` の朱の四角に「椿」一文字
- **店主印＋一言**: 最初の画面の印には「ご予約を承ります」を添え、押せることが分かるようにする
- **章番号**: 壹／貳／參／肆 を章タイトルの左に置き、真下に罫線を一本続ける。`var(--rikyu)` 色
- **季語バッジ**: 上の帯の右端、`var(--shu)` の細罫一本＋小さな明朝で「立夏 蛙始鳴」表示。狭い画面では枠を外して店名の下
- **罫線**: 太さ 1px
- **文字のリンク**: hover で細い線が右へ伸び、押すと 0.1 秒でわずかに沈む
- **ボタン**: 下の「ボタンと配置の決まり」

---

## ボタンと配置の決まり（2026-12）

| 項目 | 値 |
|---|---|
| ボタン・標準 | 文字 16px、高さ 52px（`.btn`）。お代・ご予約 |
| ボタン・小 | 文字 14px、高さ 46px（`.btn.small`）。頭の帯の「メニュー」 |
| 太さ・角丸 | 400・2px の 1 種類ずつ（店主印と同じ角丸） |
| 塗り | 主は銀朱（ご予約）、会員は深鶸。どちらも文字は白。最初の画面には塗りを置かず、店主印で招く |
| 頭の帯 | 高さ 68px（1000px 以上は 76px）、一段。狭い画面は店名・季語・「メニュー」だけ |
| メニュー | 障子の形。桟で区切った 2 列に行き先、下の腰板に「ご予約」。0.32 秒で右から引かれる |
| 節の間隔 | 上下 72px（1000px 以上は 112px） |
| 左端 | 見出し・カード・一覧・随筆の番号を同じ線にそろえる |
| 文字の色 | 線と面は `--shu` `--hiwa` `--rikyu`、文字は `--shu-ji` `--hiwa-ji` `--rikyu-ji`、墨の地の朱は `--shu-akari` |
| 日本語の折れ方 | 見出しは語のまとまり（`.ph`）、短い説明文は `word-break:keep-all` と `<wbr>` で文節ごと |
| その店らしい動き | 水の輪。ご予約の節の「ご予約を承ります」を押した所から、墨の地に輪が三つ広がる（0.14 秒ずつ遅れて 0.9 秒、長く押すほど大きい）。手本は UI Moments の Ripple Pad |

---

## 6. References

### 参照サイト
- [Aman Spa](https://www.aman.com/spa) — retreat の静寂、余白支配、自然素材の写真扱い、CTA の押し付けない動詞
- [星のや・界](https://www.hoshinoresorts.com/jp/hotels/kai/) — 季節季語と感情価値の接続、明朝主体の階層設計
- [SaunaLab](https://saunalab.jp/) — 日本のリトリート系ロゴと配色のトーン参考

### Fonts
- [Shippori Mincho B1](https://fonts.google.com/specimen/Shippori+Mincho+B1) — 主見出し（縦組み対応）
- [Yuji Syuku](https://fonts.google.com/specimen/Yuji+Syuku) — 副見出し（個性ある明朝）
- [Noto Sans JP](https://fonts.google.com/noto/specimen/Noto+Sans+JP) — 本文
- [Inter](https://fonts.google.com/specimen/Inter) — ラテン併記

### 写真（Unsplash、無料の利用条件）

替えるときは、写真を目で見て、見出し・説明文・`alt` と合うことを確かめてから差し替える。

| 場所 | 写っているもの | 頁 |
|---|---|---|
| ヒーロー | 障子の光が畳に落ちる広間 | [OYR2mPD3yRY](https://unsplash.com/photos/OYR2mPD3yRY) |
| 椿の間 | 葉のあいだの紅い椿一輪 | [dWgAH0eBja4](https://unsplash.com/photos/dWgAH0eBja4) |
| 露地の間 | 緋毛氈の座敷から望む古木の庭 | [toftUrCCSQs](https://unsplash.com/photos/toftUrCCSQs) |
| 苔の間 | 苔色の壁に掛けた軸と壺 | [2WaUtK4lU5w](https://unsplash.com/photos/2WaUtK4lU5w) |
| 月の間 | 葉の影の向こうの満月 | [k25mGIkBelU](https://unsplash.com/photos/k25mGIkBelU) |
| 椿油 | コルク栓の油の瓶（切り抜き） | [r40EYKVyutI](https://unsplash.com/photos/r40EYKVyutI) |
| 木櫛 | 木の櫛の歯（刻印の英字が入らない切り抜き） | [kkQdRnasB98](https://unsplash.com/photos/kkQdRnasB98) |
| 湯桶 | 桶と柄杓からこぼれる水 | [Qnf_JasnPoM](https://unsplash.com/photos/Qnf_JasnPoM) |
| 墨と硯 | 硯の脇で筆を下ろす手元 | [vJqSAasmCEY](https://unsplash.com/photos/vJqSAasmCEY) |
| 和ろうそく | 暗がりの炎ひとつ | [WWIPWbFRRB8](https://unsplash.com/photos/WWIPWbFRRB8) |
| 水 | 石の水鉢の水紋 | [qAiBl_g7to0](https://unsplash.com/photos/qAiBl_g7to0) |
| 椿木　縁 | うしろから見た結い髪と襟（顔の入らない切り抜き） | [sPtSGKS_4-c](https://unsplash.com/photos/sPtSGKS_4-c) |
| 玻璃　静 | 濡れた髪に湯を当てて流す両手（顔の入らない切り抜き） | [AU190MciBV4](https://unsplash.com/photos/AU190MciBV4) |
| 篠原　詩織 | 京の坂道の着物の後ろ姿と帯 | [8K_VKzgsCH4](https://unsplash.com/photos/8K_VKzgsCH4) |

### 同シリーズ参照
- [beauty-salon 親 README](../README.md)（実装フェーズで作成）
- [fitness-gym/totonoi spec](../../fitness-gym/totonoi/spec.md) — 和モダン・余白・縦組み明朝の系譜（最も近い兄弟ペルソナ）
- [seasidebookshop/fuyunagi spec](../../seasidebookshop/fuyunagi/spec.md) — 和の静の表現
- [vintage-sundries/mingei spec](../../vintage-sundries/mingei/spec.md) — 縦組み・余白・明朝・印章モチーフ

### 上位計画
- [PLAN_BEAUTY_SALON.md](../../PLAN_BEAUTY_SALON.md) — シリーズ全体の方向性と 4 ペルソナの位置付け
