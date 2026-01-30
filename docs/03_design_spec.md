# デザイン仕様書

## 概要

本ドキュメントでは、FlowAI LPのビジュアルデザインに関する仕様を定義します。

---

## 1. カラーパレット

### 1.1 プライマリカラー

| 名称 | HEX | RGB | 用途 |
|------|-----|-----|------|
| Primary | `#6366F1` | rgb(99, 102, 241) | CTAボタン、アクセント |
| Primary Dark | `#4F46E5` | rgb(79, 70, 229) | ホバー状態 |
| Primary Light | `#818CF8` | rgb(129, 140, 248) | 薄いアクセント |

### 1.2 セカンダリカラー

| 名称 | HEX | RGB | 用途 |
|------|-----|-----|------|
| Secondary | `#10B981` | rgb(16, 185, 129) | 成功、ポジティブ表現 |
| Accent | `#F59E0B` | rgb(245, 158, 11) | 注目ポイント |

### 1.3 ニュートラルカラー

| 名称 | HEX | RGB | 用途 |
|------|-----|-----|------|
| Gray 900 | `#111827` | rgb(17, 24, 39) | 見出しテキスト |
| Gray 700 | `#374151` | rgb(55, 65, 81) | 本文テキスト |
| Gray 500 | `#6B7280` | rgb(107, 114, 128) | 補助テキスト |
| Gray 200 | `#E5E7EB` | rgb(229, 231, 235) | ボーダー |
| Gray 100 | `#F3F4F6` | rgb(243, 244, 246) | 背景（セクション区切り） |
| White | `#FFFFFF` | rgb(255, 255, 255) | 背景 |

### 1.4 グラデーション

```css
/* ヒーローセクション背景 */
--gradient-hero: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* CTAセクション背景 */
--gradient-cta: linear-gradient(135deg, #6366F1 0%, #8B5CF6 100%);

/* 装飾用 */
--gradient-accent: linear-gradient(90deg, #6366F1 0%, #10B981 100%);
```

---

## 2. タイポグラフィ

### 2.1 フォントファミリー

```css
/* 日本語 + 英数字 */
font-family: 'Noto Sans JP', -apple-system, BlinkMacSystemFont,
             'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
```

### 2.2 フォントスケール

| 要素 | PC | タブレット | モバイル | Weight | Line Height |
|------|-----|-----------|---------|--------|-------------|
| H1（ヒーロー） | 56px | 44px | 32px | 700 | 1.2 |
| H2（セクション） | 40px | 32px | 28px | 700 | 1.3 |
| H3（カード見出し） | 24px | 22px | 20px | 600 | 1.4 |
| Body Large | 18px | 18px | 16px | 400 | 1.7 |
| Body | 16px | 16px | 14px | 400 | 1.7 |
| Body Small | 14px | 14px | 13px | 400 | 1.6 |
| Caption | 12px | 12px | 12px | 400 | 1.5 |

### 2.3 テキストカラー

| 用途 | カラー |
|------|--------|
| 見出し | Gray 900 (`#111827`) |
| 本文 | Gray 700 (`#374151`) |
| 補助テキスト | Gray 500 (`#6B7280`) |
| 白背景上のリンク | Primary (`#6366F1`) |
| 暗い背景上のテキスト | White (`#FFFFFF`) |

---

## 3. スペーシングシステム

### 3.1 基本単位

基本単位: `8px`

| 名称 | サイズ | 用途例 |
|------|--------|--------|
| xs | 4px | アイコンとテキストの間 |
| sm | 8px | 要素内の小さな余白 |
| md | 16px | カード内のパディング |
| lg | 24px | セクション内の要素間 |
| xl | 32px | カード間のギャップ |
| 2xl | 48px | セクション間のマージン |
| 3xl | 64px | 大きなセクション区切り |
| 4xl | 80px | ヒーローセクションのパディング |
| 5xl | 120px | セクション上下のパディング |

### 3.2 コンテナ幅

| サイズ | 最大幅 |
|--------|--------|
| Small | 640px |
| Medium | 768px |
| Large | 1024px |
| XLarge | 1280px |
| Full | 100% |

```css
.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 24px;
}

@media (max-width: 768px) {
  .container {
    padding: 0 16px;
  }
}
```

---

## 4. コンポーネントスタイル

### 4.1 ボタン

#### プライマリボタン
```css
.btn-primary {
  background: #6366F1;
  color: #FFFFFF;
  padding: 16px 32px;
  border-radius: 8px;
  font-weight: 600;
  font-size: 16px;
  transition: all 0.2s ease;
  box-shadow: 0 4px 14px 0 rgba(99, 102, 241, 0.4);
}

.btn-primary:hover {
  background: #4F46E5;
  transform: translateY(-2px);
  box-shadow: 0 6px 20px 0 rgba(99, 102, 241, 0.5);
}
```

#### セカンダリボタン
```css
.btn-secondary {
  background: transparent;
  color: #6366F1;
  padding: 16px 32px;
  border: 2px solid #6366F1;
  border-radius: 8px;
  font-weight: 600;
  font-size: 16px;
  transition: all 0.2s ease;
}

.btn-secondary:hover {
  background: #6366F1;
  color: #FFFFFF;
}
```

### 4.2 カード

```css
.card {
  background: #FFFFFF;
  border-radius: 16px;
  padding: 32px;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1),
              0 2px 4px -1px rgba(0, 0, 0, 0.06);
  transition: all 0.3s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1),
              0 10px 10px -5px rgba(0, 0, 0, 0.04);
}
```

### 4.3 入力フィールド

```css
.input {
  width: 100%;
  padding: 14px 16px;
  border: 2px solid #E5E7EB;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.2s ease;
}

.input:focus {
  outline: none;
  border-color: #6366F1;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
}
```

---

## 5. アイコンスタイル

### 5.1 アイコンサイズ

| サイズ | ピクセル | 用途 |
|--------|----------|------|
| Small | 16px | インラインアイコン |
| Medium | 24px | ナビゲーション、リスト |
| Large | 32px | カード内アイコン |
| XLarge | 48px | 機能アイコン |
| 2XLarge | 64px | ヒーローアイコン |

### 5.2 アイコンカラー

- 通常: Gray 500 (`#6B7280`)
- アクティブ: Primary (`#6366F1`)
- 機能アイコン: Primary背景 + White

---

## 6. アニメーション

### 6.1 トランジション

```css
/* 標準トランジション */
--transition-fast: 0.15s ease;
--transition-normal: 0.2s ease;
--transition-slow: 0.3s ease;

/* イージング関数 */
--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
```

### 6.2 スクロールアニメーション

```css
/* フェードイン（下から） */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fadeInUp 0.6s var(--ease-out-expo) forwards;
}
```

### 6.3 ホバーアニメーション

| 要素 | アニメーション |
|------|---------------|
| ボタン | Y軸-2px移動 + シャドウ強化 |
| カード | Y軸-4px移動 + シャドウ強化 |
| リンク | 下線のスライドイン |
| アイコン | スケール1.1倍 |

---

## 7. シャドウシステム

| レベル | 値 | 用途 |
|--------|-----|------|
| Shadow SM | `0 1px 2px 0 rgba(0, 0, 0, 0.05)` | 微細な立体感 |
| Shadow | `0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06)` | デフォルト |
| Shadow MD | `0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06)` | カード |
| Shadow LG | `0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05)` | ドロップダウン |
| Shadow XL | `0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04)` | モーダル、ホバー |

---

## 8. 角丸（Border Radius）

| サイズ | 値 | 用途 |
|--------|-----|------|
| Small | 4px | タグ、バッジ |
| Medium | 8px | ボタン、入力フィールド |
| Large | 12px | 小さいカード |
| XLarge | 16px | カード |
| 2XLarge | 24px | 大きなカード、モーダル |
| Full | 9999px | 丸ボタン、アバター |

---

## 9. レスポンシブデザイン

### 9.1 ブレークポイント

```css
/* モバイルファースト */
--breakpoint-sm: 640px;
--breakpoint-md: 768px;
--breakpoint-lg: 1024px;
--breakpoint-xl: 1280px;
--breakpoint-2xl: 1536px;
```

### 9.2 デバイス別の調整

| 要素 | Desktop | Tablet | Mobile |
|------|---------|--------|--------|
| ヘッダー高さ | 80px | 72px | 64px |
| セクションパディング | 120px | 80px | 60px |
| グリッドカラム | 3 | 2 | 1 |
| ボタンサイズ | 標準 | 標準 | フル幅 |

---

## 10. アクセシビリティ

### 10.1 カラーコントラスト

| 組み合わせ | コントラスト比 | 適合レベル |
|------------|---------------|-----------|
| Gray 900 on White | 16.15:1 | AAA |
| Gray 700 on White | 9.53:1 | AAA |
| Primary on White | 4.54:1 | AA |
| White on Primary | 4.54:1 | AA |

### 10.2 フォーカス状態

```css
:focus-visible {
  outline: 2px solid #6366F1;
  outline-offset: 2px;
}
```

---

## 11. CSS変数まとめ

```css
:root {
  /* Colors */
  --color-primary: #6366F1;
  --color-primary-dark: #4F46E5;
  --color-primary-light: #818CF8;
  --color-secondary: #10B981;
  --color-accent: #F59E0B;

  --color-gray-900: #111827;
  --color-gray-700: #374151;
  --color-gray-500: #6B7280;
  --color-gray-200: #E5E7EB;
  --color-gray-100: #F3F4F6;
  --color-white: #FFFFFF;

  /* Typography */
  --font-family: 'Noto Sans JP', sans-serif;

  /* Spacing */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;
  --space-3xl: 64px;
  --space-4xl: 80px;
  --space-5xl: 120px;

  /* Border Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-2xl: 24px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
  --shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
  --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
  --shadow-xl: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);

  /* Transitions */
  --transition-fast: 0.15s ease;
  --transition-normal: 0.2s ease;
  --transition-slow: 0.3s ease;
}
```
