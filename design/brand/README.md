# GIKOU 寄木ロゴ

最初に [デザイン仕様書](../README.md) の配色と利用箇所を確認してください。[名刺の寸法と配置](../business-card/README.md) も参照できます。

完成したロゴの原本は [六角形のロゴ](../../public/gikou-yosegi.svg) と [横長のロゴタイプ](../../public/gikou-type.svg) です。どちらも背景が透明で、文字もパスで描いています。サイトではそれぞれ `/gikou-yosegi.svg` と `/gikou-type.svg` を参照します。

| 用途 | ファイル |
| --- | --- |
| 名刺と同じロゴを配置 | [透過PNG 3200 × 2900](gikou-yosegi.png) |
| ヘッダーなど幅の広い場所 | [透過PNG 3570 × 420](gikou-type.png) |
| 文字のない六角形 | [SVG](gikou-symbol.svg)・[透過PNG](gikou-symbol.png) |
| 六角枠・内側のG・K・文字を別々に編集 | [4層のSVG](gikou-layers.svg) |
| 色を参照 | [カラーコード](colors.json) |

縦横比を固定して拡大縮小します。元のロゴの中央は薄いベージュです。背景に重ねたときは GIKOU の文字の両端も見えるか確認してください。Web の本文と見出しは `src/styles/theme.css` で指定しています。
