# 『ゼロから作る Deep Learning ❷』の正誤表

下記の誤りがありました。お詫びして訂正いたします。

本ページに掲載されていない誤植など間違いを見つけた方は、[japan＠oreilly.co.jp](<mailto:japan＠oreilly.co.jp>)までお知らせください。

### 第1刷

|頁            |誤  |正  |
|:--           |:-- |:-- |
|2章 P.80 L.7  |この`verbose`は大きなコーパスを扱う際に、`verbose=True`とすることで、進行状況を確認する用途に利用します。中身の実装は、式(2.6)をそのまま実装したものです。ひとつ補足すると、ここでは`np.log2(0)=-inf`を避けるために`eps`という微小な値を使用しています。 |<img src=https://user-images.githubusercontent.com/8306554/43496470-8ac7fa60-9578-11e8-84f2-6847f5480598.png width=3000> |
