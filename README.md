# instant-quote-calculator

> Upload a 3D model, get an instant price. A self-service quoting web app for 3D printing services.

[English](#english) · [日本語](#日本語)

![Instant quote with 3D preview](docs/2-quote.png)

> 🔒 Source code is private. **Available to prospective clients on request.** Contact me through [Magdapio Technology Solutions on GitHub](https://github.com/magdapio-tech).

---

## English

### The problem

3D printing shops lose hours answering "how much would this cost?" emails. Each request means opening the file in slicer software, estimating material and machine time, and writing a quote by hand, while the customer waits and often goes elsewhere.

### The solution

**PrintQuote** lets customers drop an STL file into a web page and see the price, weight, print time and lead time in seconds. When they're happy, they send the quote as a request. The shop controls every pricing rule from an admin panel, and the pricing formulas never leave the server.

### Features

- **Drag-and-drop STL upload** (binary and ASCII), with an interactive 3D preview in the material's color
- **Instant price** that updates as the customer changes material, quality, infill, supports or quantity
- **Full cost breakdown:** material, machine time, setup, service, quantity discount and minimum order
- **Printer-fit check:** warns when a model is larger than the build volume
- **Printable quote document:** one click to print or save as PDF
- **Quote requests:** the customer sends their contact details with the quote, and the shop tracks each request (new → contacted → won / lost)
- **Admin pricing editor:** materials (density, price per kg, color), quality presets, machine rate, markup, minimum order, quantity discount tiers and lead-time rules
- **English / Japanese** interface; follows the browser language by default
- **Server-side pricing:** customers see the price, never the formulas or your costs
- Responsive, works on phones

### Screenshots

| Upload | Printable quote |
|---|---|
| ![Upload](docs/1-upload.png) | ![Printable quote](docs/3-printable-quote.png) |

| Admin: pricing rules | Admin: quote requests |
|---|---|
| ![Pricing rules](docs/4-admin-pricing.png) | ![Requests](docs/5-admin-requests.png) |

| Japanese interface | Mobile |
|---|---|
| ![Japanese](docs/6-quote-ja.png) | <img src="docs/7-mobile.png" alt="Mobile" width="260"> |

### How it works

```
 Customer's browser                         Server (Next.js)
 ┌──────────────────────┐   STL + options   ┌────────────────────────────────┐
 │ Upload & 3D preview  │ ────────────────▶ │ Measure the model               │
 │ Options & quote card │                   │ (volume, surface, size)         │
 │ Request form         │ ◀──────────────── │ Apply the shop's pricing rules  │
 └──────────────────────┘   price breakdown │ Save quotes & requests          │
                                            └────────────────────────────────┘
 Shop owner ──▶ Admin panel ──▶ pricing rules · quote requests
```

### Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS · three.js · Vitest · Node.js

### My role

Sole developer: product design, UI/UX, 3D geometry processing, pricing engine, admin panel, bilingual interface, testing.

### Need something like this?

I build custom quoting tools, calculators and business web apps, and can adapt this to your products and pricing (CNC, laser cutting, printing, signage, furniture…).
**Get in touch:** [github.com/magdapio-tech](https://github.com/magdapio-tech)

---

## 日本語

### 課題

3Dプリントサービスでは「いくらかかりますか？」という問い合わせへの対応に多くの時間がかかります。ファイルを開き、材料と造形時間を見積もり、手作業で見積書を作る間、お客様は待たされ、他社に流れてしまうこともあります。

### 解決策

**PrintQuote** は、お客様がSTLファイルをドロップするだけで、価格・重量・造形時間・納期を数秒で表示するWebアプリです。そのまま見積依頼を送信でき、店舗側は管理画面ですべての価格ルールを設定できます。計算式やコストはサーバー側にあり、外部には公開されません。

### 主な機能

- STLファイルのドラッグ＆ドロップ（バイナリ/ASCII対応）と3Dプレビュー
- 素材・品質・充填率・サポート・数量を変えると価格を即時更新
- 材料費・機械稼働費・セットアップ費・サービス料・数量割引の内訳表示
- 造形サイズ超過の警告
- 印刷・PDF保存できる見積書
- 見積依頼の受付とステータス管理（新規 → 連絡済み → 受注／失注）
- 管理画面で素材・品質・単価・割引・納期ルールを編集
- 日本語／英語に対応（ブラウザの言語に自動で合わせる）
- スマートフォン対応

### 技術スタック

Next.js 16 · React 19 · TypeScript · Tailwind CSS · three.js · Vitest

### 担当

単独で開発（設計、UI/UX、3D形状処理、価格エンジン、管理画面、多言語対応、テスト）。

### ご相談ください

見積もりツール、計算ツール、業務用Webアプリを、御社の商品や価格体系に合わせて開発します（CNC加工、レーザー加工、印刷、看板、家具など）。
**ご連絡はこちら：** [github.com/magdapio-tech](https://github.com/magdapio-tech)

---

© 2026 Jay Arre Toque. All rights reserved. See [LICENSE](LICENSE).
