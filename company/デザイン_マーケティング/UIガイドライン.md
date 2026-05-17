# UIガイドライン — LandScope

最終更新：2026-05-17

---

## デザインコンセプト
**「信頼と明快さ」**
土地購入という大きな決断を支援するサービスとして、
情報の正確さ・見やすさ・信頼感を最優先に設計する。

---

## カラーシステム

### ブランドカラー
| 役割 | 色名 | HEX | Tailwind |
|---|---|---|---|
| プライマリ | Blue 700 | `#1d4ed8` | `bg-blue-700` |
| プライマリLight | Blue 100 | `#dbeafe` | `bg-blue-100` |
| 背景 | Slate 50 | `#f8fafc` | `bg-slate-50` |
| カード背景 | White | `#ffffff` | `bg-white` |
| ボーダー | Slate 200 | `#e2e8f0` | `border-slate-200` |
| テキスト（強） | Slate 800 | `#1e293b` | `text-slate-800` |
| テキスト（弱） | Slate 400 | `#94a3b8` | `text-slate-400` |

### リスクカラー
| レベル | 背景 | テキスト | ドット |
|---|---|---|---|
| 低リスク | Emerald 100 | Emerald 700 | Emerald 400 |
| 中リスク | Amber 100 | Amber 700 | Amber 400 |
| 高リスク | Red 100 | Red 700 | Red 400 |

### 用途地域カラー（バッジ）
| 用途地域 | バッジ色 |
|---|---|
| 商業地域 | Red 100 / Red 700 |
| 住居系地域 | Green 100 / Green 700 |
| 工業系地域 | Orange 100 / Orange 700 |
| その他 | Slate 100 / Slate 700 |

---

## タイポグラフィ

| 用途 | サイズ | ウェイト | Tailwind |
|---|---|---|---|
| セクションヘッダー | 12px | Bold | `text-xs font-bold tracking-widest` |
| カードラベル | 12px | Normal | `text-xs text-slate-400` |
| カード値（大） | 24px | Bold | `text-2xl font-bold` |
| カード値（中） | 16px | Bold | `text-base font-bold` |
| リスト項目 | 14px | Medium | `text-sm font-medium` |
| 補足テキスト | 12px | Normal | `text-xs text-slate-400` |

フォント：`'Hiragino Sans', 'Yu Gothic', sans-serif`

---

## コンポーネント仕様

### カード
```html
<div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 card-hover">
  <!-- 内容 -->
</div>
```
- 角丸：`rounded-2xl`（16px）
- シャドウ：`shadow-sm`
- ホバー：`card-hover`（Y軸-2px移動）

### バッジ
```html
<span class="badge text-xs bg-{color}-100 text-{color}-700">ラベル</span>
```
- 形状：pill（`border-radius: 9999px`）
- パディング：`px-3 py-0.5`

### セクションヘッダー
```html
<h2 class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-3 px-1">
  セクション名
</h2>
```

### リスクドットメーター
- ドット5個（幅24px × 高さ10px）
- 塗りつぶし数：低=1、中=3、高=5

---

## レスポンシブ対応

| ブレークポイント | グリッド |
|---|---|
| モバイル（〜640px） | 2カラム（`grid-cols-2`） |
| タブレット（641px〜） | 2カラム |
| デスクトップ（1024px〜） | 最大幅768px（`max-w-3xl`） |

---

## アニメーション
| 種類 | 効果 |
|---|---|
| 結果表示 | `fadeIn`（0.4秒、translateY 12px→0） |
| カードホバー | `translateY(-2px)` + シャドウ強化（0.15秒） |
| ローディング | 回転スピナー（0.7秒） |

---

## 改善候補（バックログ）
- [ ] ダークモード対応
- [ ] 地図をフルスクリーン表示できるボタン
- [ ] リスク項目を折りたたみ表示（コンパクトモード）
- [ ] 結果シェア用のOGP画像生成
