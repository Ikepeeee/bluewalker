# Blue@walker

**キーボードを適当に叩くだけで、天才ハッカーになれる。**

ドラマに出てくる天才ハッカーのように、何も考えずにキーボードを連打してください。それらしいコマンドが勝手に打ち込まれ、Enter で実行されていきます。

7か国のサーバーを経由し、防壁9枚を突破し、停電を乗り越え、敵ハッカー10人を撃退し、ついに敵組織の静止衛星を乗っ取った先で手に入る「最重要機密」とは……。

▶ **[遊ぶ](https://ikepeeee.github.io/bluewalker/)**

## 遊び方

- PC：キーボードを適当に打つ。コマンドを打ち終えたら Enter
- スマホ：画面を適当に連打。打ち終えたら ENTER ボタン
- 速く打つと、何かが起きます
- 打ち終えても連打をやめなければ、何かが起きます

## 隠し要素

10個以上あります。中身は書きません。

<details>
<summary>ヒント（ネタバレ注意）</summary>

- あるキーを5回続けて押すと、対話シェルに降りられます（スマホはタイトルを5回タップ）
- そこから先は、だいたい Linux です。Tab も効きます
- 手元の `top_secret/` には鍵がかかっています
- 近くには、侵入できそうなサーバーがいくつかあります

</details>

## 安心してください

- すべて演出です。実際のスキャン、侵入、攻撃は一切行いません。出てくるサーバーもすべて架空です
- 外部への通信は、天気予報の取得（[Open-Meteo](https://open-meteo.com/)）と衛星写真の取得（[EOX](https://s2maps.eu)）だけです
- 開始画面で「位置情報を使う」を選んだときだけ、端末の位置を使います。位置は約1kmの精度に丸め、さらにランダムにずらしてから使います。衛星写真は街の形が分かる程度までしか寄らず、家は写りません。位置は天気と衛星写真の取得先以外には送りません
- 1ファイルの HTML とバニラ JS だけで動きます。ビルドも依存パッケージもありません

## 注意

非公式のファンメイドです。テレビ局、制作会社、出演者とは一切関係ありません。

## クレジット

- 天気データ：[Open-Meteo.com](https://open-meteo.com/)（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)）
- 衛星写真：Sentinel-2 cloudless - [https://s2maps.eu](https://s2maps.eu) by [EOX IT Services GmbH](https://eox.at)（Contains modified Copernicus Sentinel data 2016 & 2017、[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)）
- フォント：[JetBrains Mono](https://www.jetbrains.com/lp/mono/)（Google Fonts 経由）

## ライセンス

MIT
