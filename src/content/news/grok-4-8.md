---
title: Grok 4.8 はまだ予告だけ。今日使うのは 4.7
description: "2026-12-23 のモデル一覧に、Grok 4.8 も 4.9 もありません。今日使うのは Grok 4.7 です。Elon Musk は 12月18日の投稿で、4.8 を来週出すが一番ではない、と書きました。4.9 は 3 週間から 4 週間後の予定です。Grok 5.0 の名前も単価も、その投稿にはありません。"
published: "2026-12-18"
last_verified: "2026-12-23"
source_url:
  - https://x.com/elonmusk/status/2133743338071212488
  - https://x.com/elonmusk/status/2133751013802668205
  - https://x.com/elonmusk/status/2135246488980639990
  - https://x.com/elonmusk/status/2132511126512431471
  - https://docs.grok.com/developers/models
  - https://docs.grok.com/developers/release-notes
  - https://spacexsi.com/news
  - https://spacexsi.com/news/series-e
  - https://x.com/elonmusk/status/2099308197802631191
  - https://x.com/elonmusk/status/2099458047408013751
  - https://x.com/elonmusk/status/2099455592670634034
  - https://x.com/elonmusk/status/2120088070443655190
  - https://x.com/elonmusk/status/2120099798078656909
  - https://x.com/elonmusk/status/2122750790708154666
  - https://x.com/elonmusk/status/2123226994246828250
---

## 何が変わったか

2026-12-18、Elon Musk が X の投稿で、次に出すモデルの予定を三つ書きました。これは本人の投稿で、SpaceXSI の発表ページではありません。今日使うのは Grok 4.7 で、<mark>Grok 4.8</mark> はまだ投稿に書かれた予定です。記事のいちばん上の図に、読み方を 4 行でまとめました。

どれも本人が書いた予定です。1.7兆パラメータのモデルは RL の途中で、来週 Grok 4.8 として出すそうです。Grok 4.7 よりかなり良くなるけれど、まだ一番のモデルではない、とも書いています。1.8兆パラメータの looped のモデルは来週に学習が終わり、そのあと RL に進んで、3 週間から 4 週間後に Grok 4.9 として出す予定です。いまのところ手ごたえは強い、とも書いています。三つ目は Grok 3.6T です。これも looped で、12月24日に学習を始めるそうです。版の番号は付いていません。上位に入らなかったら驚く、と本人は書いています。

<blockquote>
  <p>Grok 1.7T is in RL and releases next week as Grok 4.8. Major improvement over Grok 4.7, but not yet a leading model.</p>
</blockquote>

<p>出典は <a href="https://x.com/elonmusk/status/2133743338071212488" rel="external noopener">Elon Musk の 2026-12-18 の投稿</a>です。</p>

2026-12-23 の <a href="https://spacexsi.com/news" rel="external noopener">SpaceXSI のニュース</a>は、Grok 4.7 で止まっています。同じ日の <a href="https://docs.grok.com/developers/models" rel="external noopener">開発者向けのモデル一覧</a>が勧めているのも Grok 4.7 です。<a href="https://docs.grok.com/developers/release-notes" rel="external noopener">12月のリリースノート</a>にも 4.8 の項目はありません。

<blockquote>
  <p>For everything else, including code, use Grok 4.7. It is the most capable model we’ve built.</p>
</blockquote>

<p>2026-12-23 の <a href="https://docs.grok.com/developers/models" rel="external noopener">モデル一覧</a>にある文です。</p>

## どの画面で使えて、いくら払うか

投稿に書いてあるのは、出す時期とパラメータの数だけです。どの画面でいつ使えるかは書いてありません。grok.com のチャット画面は、このメモでは確かめていません。いま使っている画面に出ているモデル名を見てください。開発者向けの一覧に出ている最新の名前は Grok 4.7 です。

API の単価表にも 4.8 と 4.9 の行はありません。2026-12-23 の一覧では、Grok 4.7 の単価がプロンプトの長さで分かれます。<span class="num">20</span> 万トークン未満は入力 <span class="num">$2</span>、キャッシュ入力 <span class="num">$0.50</span>、出力 <span class="num">$6</span> です。<span class="num">20</span> 万トークン以上は入力 <span class="num">$4</span>、キャッシュ入力 <span class="num">$1</span>、出力 <span class="num">$12</span> です。どれも 100 万トークンあたりの値段です。12月の投稿に、月額の話は出てきません。契約の分け方は <a href="/tips/free-vs-supergrok/">Heavy を解約して入り直した</a>に書きました。4.7 の単価と第三者が測った点数は <a href="/news/grok-4-7/">Grok 4.7 は一番ではない</a>にあります。

## 本人が書いた数字

<div class="table-scroll">

| 投稿の名前 | 2026-12-18 の文 |
|---|---|
| Grok 4.8 | 1.7兆パラメータ。RL の途中。来週出す。4.7 より良くなる。一番ではない |
| Grok 4.9 | 1.8兆パラメータ。looped。来週に学習が終わる。そのあと RL。3 週間から 4 週間後に出す。手ごたえは強い |
| Grok 3.6T | looped。12月24日から学習を始める。版の番号は無い。上位に並ばないなら自分は驚く |

</div>

looped は、本人がその二つのモデルに付けた語です。層を何回通すのか、この投稿は説明していません。RL の中身も、投稿では説明していません。

同じ日の返信で、本人は 3.6兆の学習について書いています。最初から 1.8兆の 2 倍の長さの文脈で学習させ、学習に使うトークンもほぼ 2 倍にしたいそうです。何トークンかは書いてありません。

<blockquote>
  <p>The 3.6T will train from the beginning with double the context length of the 1.8T and hopefully almost double the unique tokens.</p>
</blockquote>

<p>出典は <a href="https://x.com/elonmusk/status/2133751013802668205" rel="external noopener">Elon Musk の 2026-12-18 の返信</a>です。</p>

2026-12-22 の投稿によると、1.8兆の looped は今週、学習が終わります。本人は、結果は本物だと書いています。3.6兆の looped は週の終わりに学習を始めるそうです。配るには大きすぎるので、ほかのモデルの教師役と RL の採点役に回す、という説明です。学習を始める日は、12月18日の投稿では 12月24日、12月22日の投稿では週の終わりでした。

<blockquote>
  <p>The 3.6T looped starts training end of week. Too big to serve efficiently, but it will be a great teacher / RL evaluator.</p>
</blockquote>

<p>出典は <a href="https://x.com/elonmusk/status/2135246488980639990" rel="external noopener">Elon Musk の 2026-12-22 の投稿</a>です。</p>

## 第三者の点数

2026-12-23 の時点で、Artificial Analysis にも Vals にも、Grok 4.8 の点数はありません。4.7 を出した翌日に第三者が測った点は、<a href="/news/opus-5-5-gpt-6/">翌日の点では、Grok 4.7 は負けた</a>に書きました。4.8 の点は、そのページにも、12月の投稿にもありません。

## 前に言っていたこと

2026-09-14 の投稿では、Grok 4.8 は 2.5兆パラメータでした。今週中に学習が終わって RL が始まる、とも書いていました。同じ日の別の投稿には、4.8 は目に見えて良くなる、4.9 はたぶん Astra と Fable のあたり、Grok 5 は今あるどれより上かもしれない、とあります。AGI にどれだけ近いかを聞かれて、届くのは Grok 5 だと答えています。

2026-11-10 の投稿には、学習と推論を C と C++ で書き直したので時間がかかった、とあります。事前の学習は終わって 4.8 は RL に入り、その週のうちに Grok Bot の利用者へ少しずつ出す、という話でした。4.7 とは別物になる、とも書いています。同じ日のもう一つの投稿では Opus 5.5 を傑作と呼び、Grok 5 はそれを超えるはずだ、時期は 2 か月か 3 か月先かもしれない、と続けています。

2026-11-17 の投稿では、4.8 は一般に出ていません。試しているのは社内だけだ、とあります。2026-11-19 の投稿には、4.8 の候補がいくつかあり、どれを広く出すかはまだ決めていない、とあります。

2026-12-14 の投稿の時点で、1.7兆はまだ出ていませんでした。本人は、これまででいちばん良いモデルで、2.5兆をはっきり上回ったと書いています。1.8兆の looped は 1.7兆よりずっと良くなる、とも書いています。12月18日に 4.8 の名前が付いたのは、この 1.7兆です。

2026-01-06 の資金調達のページには、“Grok 5 is currently in training.” という一文が残っています。一方、12月の投稿で 3.6兆に付いている名前は Grok 3.6T で、Grok 5 の名前は出てきません。

## どうするか

今日使うモデルは Grok 4.7 です。月額の契約は 12月の投稿では変わりません。次に見る場所は二つです。一つはモデル一覧で、`grok-4.8` の行が増えたかを見ます。もう一つは SpaceXSI のニュースで、4.8 の発表が載ったかを見ます。4.6 と 4.7 は、どちらにも名前があります。12月18日の投稿が言う「来週」は、12月23日の時点ではまだ終わっていません。

## 関連する TIPS

払う場所は、<a href="/tips/free-vs-supergrok/">Heavy を解約して入り直した</a>に書きました。今のモデルの単価と点は、<a href="/news/grok-4-7/">Grok 4.7 は一番ではない</a>にあります。チャットと Grok Bot と Grok Build の分け方は、<a href="/tips/bot-build-chat-map/">別の道具に分けた説明</a>にあります。

## よくある取り違え

- 「4.8 は、もう出ている」: 2026-12-23 のニュースとモデル一覧は Grok 4.7 までです。12月18日の投稿が言う「来週」は、12月23日にはまだ終わっていません
- 「4.8 が出れば、一番になる」: 本人は、4.7 よりかなり良くなるが、まだ一番のモデルではないと書いています
- 「4.8 は、9月の 2.5兆のまま」: 2026-09-14 の投稿は 2.5兆です。2026-12-18 の投稿が 4.8 と呼ぶのは 1.7兆です。2026-12-14 の投稿には、1.7兆が 2.5兆を上回ったとあります
- 「3.6兆は Grok 5.0 で、チャットに出る」: 12月の投稿に 5.0 の名前はありません。2026-12-22 の投稿には、配るには大きすぎるので教師役と採点役に使う、とあります
- 「来週は、製品ページの発売日」: 発売日を書いた発表ページはありません。2026-09-14 と 2026-11-10 の投稿も「今週」と書きましたが、そのあと一般公開のページは出ていません
