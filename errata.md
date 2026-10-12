# 『ゼロから作る Deep Learning ❷』の正誤表

下記の誤りがありました。お詫びして訂正いたします。

本ページに掲載されていない誤植など間違いを見つけた方は、[japan＠oreilly.co.jp](<mailto:japan＠oreilly.co.jp>)までお知らせください。

### 第3刷まで

|頁               |誤  |正  |
|:--              |:-- |:-- |
|6章 P.272 L.4    |パープレキシティ（`best_ppl`）を下回った場合、学習係数を1/4にします。 |パープレキシティ（`best_ppl`）を上回った場合、学習係数を1/4にします。 |
|7章 P.307 L.20   |`id_to_char, verbose)` |`id_to_char, verbose, is_reverse)` |

### 第2刷まで

|頁               |誤  |正  |
|:--              |:-- |:-- |
|2章 P.71 L.3     |共起行列（co-occurence matrix） |共起行列（co-occurrence matrix） |

### 第1刷

|頁               |誤  |正  |
|:--              |:-- |:-- |
|1章 P.29 L.7     |`np.sum()`の結果の形状は`(1, N)`になり、`keepdims=False`の場合は`(N,)`になります。 |`np.sum()`の結果の形状は`(1, D)`になり、`keepdims=False`の場合は`(D,)`になります。 |
|1章 P.38 図1-30  |Cross Etropy Error |Cross Entropy Error |
|2章 P.80 L.2     |`if cnt % (total//100) == 0:` |`if cnt % (total//100 + 1) == 0:` |
|2章 P.80 L.7     |中身の実装は、式(2.6)をそのまま実装したものです。ひとつ補足すると、ここでは`np.log2(0)=-inf`を避けるために`eps`という微小な値を使用しています。 |<img src=https://user-images.githubusercontent.com/8306554/43496470-8ac7fa60-9578-11e8-84f2-6847f5480598.png width=3000> |
|4章 P.172 図4-23 |<img src=https://user-images.githubusercontent.com/8306554/47470615-7ad42f00-d841-11e8-8912-bf9c08e8be82.png width=3000> |<img src=https://user-images.githubusercontent.com/8306554/47470645-a820dd00-d841-11e8-8d55-1c358d70582d.png width=3000> |
|6章 P.265 L.8    |ランダムパータン |ランダムパターン |
|7章 P.307 L.3    |`hideen_size = 128` |`hidden_size = 128` |
|7章 P.307 L.8    |`model = Seq2seq(vocab_size, wordvec_size, hideen_size)` |`model = Seq2seq(vocab_size, wordvec_size, hidden_size)` |
|7章 P.317 L.11   |`# model = Seq2seq(vocab_size, wordvec_size, hideen_size)` |`# model = Seq2seq(vocab_size, wordvec_size, hidden_size)` |
|7章 P.317 L.12   |`model = PeekySeq2seq(vocab_size, wordvec_size, hideen_size)` |`model = PeekySeq2seq(vocab_size, wordvec_size, hidden_size)` |
|8章 P.349 図8-21 右上  |[am, a, cat, <eos>] |[I, am, a, cat, <eos>] |

