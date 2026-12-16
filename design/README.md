# GIKOU サイト・ロゴ・名刺のデザイン仕様書

基準は寄木ロゴ 07 と名刺第6稿。Web は公開ページ全体で生成りの背景、茶の文字、赤茶のアクセント、淡い桜色の下帯を共有する。

## 変更する場所を選ぶ

| 変えたいもの | 最初に開く場所 | 反映先 |
| --- | --- | --- |
| 色、書体、余白、スマホ表示 | [theme.css](../src/styles/theme.css) | 全ページ。共通の初期値は [tokens.css](../src/styles/tokens.css) |
| ページの本文・ボタンの文言 | EmDash の pages で対象の slug を開く | トップは home、他は works、privacy など。seed はローカルの初期データ |
| ロゴまたは見出しの配置 | [Hero.astro](../src/components/blocks/Hero.astro) と [ロゴ素材](brand/README.md) | 画像指定の有無で表示が変わる |
| ヘッダーとフッターのリンク | [site.config.ts](../src/site.config.ts) | 共通のナビゲーション |
| 本文の組み方、404 | [PageView.astro](../src/components/PageView.astro)・[404.astro](../src/pages/404.astro) | ページタイトル、本文、見つからないページ |
| 名刺の名前、肩書き、電話番号、URL | [名刺の仕様と手順](business-card/README.md) | 個人用の編集元は手元の private フォルダ |

**このリポジトリは公開。** 名刺の個人用データやそのスクリーンショットは `design/business-card/private/` に保管する。Gitに登録する前に差分を確認する。サイトを配信する `public/` に置いたファイルはURLから直接取得できる。

## 配色

[色見本のJSON](brand/colors.json) を他の制作物から参照できる。CSS・SVG・名刺の生成コードはこのJSONを自動で読み込まない。色を変更する際は実際に使用するファイルとこの表も合わせて更新する。CMYKは第6稿PDFの指定値で、順番は C / M / Y / K、単位は％。

| キー | RGB | 印刷用CMYK | 使う場所 |
| --- | --- | --- | --- |
| paper | `#F6EDDF` | 3 / 6 / 10.5 / 0 | 背景、名刺の地色 |
| band | `#F0DACE` | 5 / 13 / 14.5 / 0 | フッター、名刺の下帯 |
| name | `#674F41` | 44 / 54 / 63 / 35 | Web本文と大見出し、名刺の氏名と肩書き |
| rim | `#A36355` | 30 / 59 / 60 / 10 | 六角枠と内側の K、名刺のローマ字氏名と帯の全文字 |
| joint | `#BA7760` | 24 / 52 / 58 / 4 | 内側の G、帯の境界線 |
| lettering | `#E6B99E` | 8 / 25 / 32 / 1 | 六角形に重ねた横長の GIKOU |
| link | `#8A453A` | Web専用 | リンク、ボタン、横長ロゴタイプ、小見出し |

Webの主要ボタンは文字色 `#FFFBF5`、通常背景 `#8A453A`、ホバー時 `#773C32`。罫線は `#D9BCAA`。ロゴは透過・平塗りで縦横比を保つ。

## Webの書体とサイズ

[astro.config.mjs](../astro.config.mjs) で IBM Plex Sans JP の 400・500・700 を読み込む。本文はこの書体を優先し、代替は Hiragino Sans、Noto Sans JP、sans-serif。見出しは端末の Avenir Next を優先して本文用の書体に続く。CSS の指定ウェイトが端末にない場合、実際の太さはブラウザにより変わる。

| 部位 | サイズ | 太さ・字間・行高 |
| --- | --- | --- |
| トップの「技巧」 | clamp(16px, 1.4vw, 21px) | Hiragino Sans 優先、600、0.34em、1.4 |
| トップの GIKOU | clamp(62px, 7.2vw, 108px) | 600、0.09em、1.08 |
| トップの説明文 | clamp(16px, 1.38vw, 20px) | 400、0.035em、1.95 |
| 下層のページ名 | clamp(1.65rem, 3.6vw, 2.75rem) | 700、0.035em、1.45 |
| 本文内の h2 | clamp(1.2rem, 2vw, 1.55rem) | 700、0.02em、1.6 |
| 下層の本文 | clamp(1rem, 1.5vw, 1.125rem) | 400、行高1.9 |
| ヘッダーのリンク | 0.875rem | 600、0.06em |

- コンテンツの最大幅は1392px、左右の余白は `clamp(24px, 7vw, 104px)`。下層の本文枠は最大920px。
- 幅761px以上ではトップの説明を左、ロゴを右に配置する。列の比率は1.18対1、ロゴの最大幅は500px。
- 幅760px以下ではロゴを上に置き、幅を `min(76vw, 320px)` にする。GIKOU は `clamp(44px, 13vw, 68px)`、説明文は16px・行高1.8、ナビは12px。
- トップの先頭ブロックの見出しが GIKOU のときだけ「技巧」を添える。Hero の画像が空で中央揃えがオフのとき、[六角ロゴ](../public/gikou-yosegi.svg) が表示される。EmDash の画像指定があればそれが優先される。
- サイト設定にロゴ画像がない場合、ヘッダーとフッターに [横長ロゴタイプ](../public/gikou-type.svg) を使う。GIKOU の独自の字形はSVGに含まれる。

## 変更後の確認

1. Webの変更はリポジトリのルートで `pnpm typecheck`、`EMDASH_RUNTIME_MIGRATIONS=auto pnpm build`、`pnpm check-links` を順に実行する。詳しくは [開発手順](../README.md) を参照。
2. `/`、`/works`、`/privacy`、`/404` を幅320・390・768・1024・1440pxで確認する。確認点はロゴの欠け、長いURLの折り返し、現在地の下線、キーボードフォーカス、フッターのリンク。初期データに本文がない場合は実際のCMSの文面を手元のプレビューに入れて確認する。
3. 名刺は [印刷と編集の手順](business-card/README.md) に従い、Webとは別に原寸で検品する。
4. デザインの変更箇所と説明を同じ変更に含める。本番反映の承認と手順は [リポジトリの案内](../README.md) に従う。
