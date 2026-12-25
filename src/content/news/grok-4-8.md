---
title: Grok 4.8 は 1.8兆パラメータに替わった。今日使うのは 4.7
description: "2026-12-25 のモデル一覧に Grok 4.8 はありません。今日使うのは Grok 4.7 です。Elon Musk は同じ日の投稿で、4.8 を 1.8兆パラメータの looped に替える、と書きました。少なくともベータを、クリスマスのあとすぐに出すそうです。4.9 の名前は、その投稿にありません。"
published: "2026-12-25"
last_verified: "2026-12-25"
source_url:
  - https://x.com/elonmusk/status/2136222634945790377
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
  - https://artificialanalysis.ai/models
  - https://www.vals.ai/benchmarks/vals_index
---

## 何が変わったか

2026-12-25 7:08（日本時間）、Elon Musk が X の投稿で、<mark>Grok 4.8</mark> と呼ぶモデルを替える、と書きました。これは本人の投稿で、SpaceXSI の発表ページではありません。12月18日の投稿では、1.7兆パラメータのモデルを Grok 4.8、1.8兆を Grok 4.9 として出す予定でした。12月25日の投稿では、1.8兆の looped を Grok 4.8 にすると決めた、と書いています。理由は、loop しない 1.7兆を大きく上回ったから、だそうです。今日使うのは Grok 4.7 です。記事のいちばん上の図に、読み方を 4 行でまとめました。

1.8兆はいま RL の途中で、まだ上がっているそうです。何の点が上がっているかは書いてありません。少なくともベータを、クリスマスのあとすぐに出す、とも書いています。日付はありません。どの画面に出すかも書いてありません。Grok 4.9 の名前は、この投稿にありません。12月18日に 4.9 と呼んでいた 1.8兆が、4.8 の方へ回っています。

<blockquote>
  <p>We decided to go with the 1.8T looped model for Grok 4.8, as it far outperformed the 1.7T unlooped. The 1.8T is now in RL and climbing. Will release at least a beta version of it shortly after Christmas.</p>
</blockquote>

<p>出典は <a href="https://x.com/elonmusk/status/2136222634945790377" rel="external noopener">Elon Musk の 2026-12-25 7:08（日本時間）の投稿</a>です。</p>

同じ投稿の続きには、3.6兆の looped の学習が始まった、とあります。学習データは前より多いそうです。どれだけ多いかは、書いてありません。学習が終わるまで約 20 日、とも書いています。これは学習の話で、出す日ではありません。版の番号も付いていません。

2026-12-25 の <a href="https://spacexsi.com/news" rel="external noopener">SpaceXSI のニュース</a>は、Grok 4.7 で止まっています。同じ日の <a href="https://docs.grok.com/developers/models" rel="external noopener">開発者向けのモデル一覧</a>が勧めているのも Grok 4.7 です。<a href="https://docs.grok.com/developers/release-notes" rel="external noopener">12月のリリースノート</a>にも 4.8 の項目はありません。

<blockquote>
  <p>For everything else, including code, use Grok 4.7. It is the most capable model we’ve built.</p>
</blockquote>

<p>2026-12-25 の <a href="https://docs.grok.com/developers/models" rel="external noopener">モデル一覧</a>にある文です。</p>

## どの画面で使えて、いくら払うか

使える時期について投稿に書いてあるのは、ベータの「クリスマスのあとすぐに」だけです。どの画面でいつ使えるかは書いてありません。grok.com のチャット画面は、2026-12-25 もこのメモでは見ていません。いま使っている画面に出ているモデル名を見てください。開発者向けの一覧に出ている最新の名前は Grok 4.7 です。

API の単価表にも 4.8 と 4.9 の行はありません。2026-12-25 の一覧では、Grok 4.7 の単価がプロンプトの長さで分かれます。<span class="num">20</span> 万トークン未満は入力 <span class="num">$2</span>、キャッシュ入力 <span class="num">$0.50</span>、出力 <span class="num">$6</span> です。<span class="num">20</span> 万トークン以上は入力 <span class="num">$4</span>、キャッシュ入力 <span class="num">$1</span>、出力 <span class="num">$12</span> です。どれも 100 万トークンあたりの値段です。12月の投稿に、月額の話は出てきません。契約の分け方は <a href="/tips/free-vs-supergrok/">Heavy を解約して入り直した</a>に書きました。4.7 の単価と第三者が測った点数は <a href="/news/grok-4-7/">Grok 4.7 は一番ではない</a>にあります。

## 本人が書いた数字

<div class="table-scroll">

| 投稿の名前 | 2026-12-25 の文 |
|---|---|
| Grok 4.8 | 1.8兆パラメータの looped。1.7兆を大きく上回った。RL の途中で、まだ上がっている。少なくともベータを、クリスマスのあとすぐに出す |
| 1.7兆 | loop しない方。4.8 の名前は、この投稿では付いていない |
| Grok 4.9 | この投稿に名前はない。12月18日に 4.9 と呼んだ 1.8兆は、4.8 の方へ回っている |
| Grok 3.6T | looped。学習は始まっている。終わるまで約 20 日。版の番号は無い |

</div>

looped は、本人が 1.8兆と 3.6兆に付けた語です。1.7兆は unlooped と呼んでいます。looped が何を指すのか、この投稿は説明していません。RL の中身も、投稿では説明していません。

## 第三者の点数

2026-12-25 の <a href="https://artificialanalysis.ai/models" rel="external noopener">Artificial Analysis のモデル比較</a>の文面に、Grok 4.8 の名前はありません。見えた Grok は Grok 4.7 です。点数の図までは見ていません。<a href="https://www.vals.ai/benchmarks/vals_index" rel="external noopener">2026-12-22 の Vals Index</a>の掲載モデルにも、Grok 4.8 はありません。4.7 を出した翌日に第三者が測った点は、<a href="/news/opus-5-5-gpt-6/">翌日の点では、Grok 4.7 は負けた</a>に書きました。

## 前に言っていたこと

2026-12-18 の投稿では、1.7兆が RL の途中で、来週 Grok 4.8 として出す、とありました。Grok 4.7 よりかなり良くなるけれど、まだ一番のモデルではない、とも書いています。1.8兆の looped は来週に学習が終わり、そのあと RL に進んで、3 週間から 4 週間後に Grok 4.9 として出す予定でした。いまのところ手ごたえは強い、とも書いています。Grok 3.6T は 12月24日に学習を始める、とも書いていました。この「来週」と「4.9」は、12月25日の投稿で別の予定に替わっています。

2026-12-22 の投稿では、1.8兆の looped は今週、学習が終わる、とありました。結果は本物だ、とも書いています。3.6兆は週の終わりに学習を始め、配るには大きすぎるので教師役と RL の採点役に回す、という説明でした。12月25日の投稿は、学習が始まっていることと、終わるまで約 20 日であることだけを書いています。教師役と採点役には触れていません。

2026-12-14 の投稿の時点で、1.7兆はまだ出ていませんでした。本人は、これまででいちばん良いモデルで、2.5兆をはっきり上回ったと書いています。1.8兆の looped は 1.7兆よりずっと良くなる、とも書いています。12月18日に 4.8 の名前が付いたのは、この 1.7兆です。12月25日に 4.8 の名前が付いたのは、1.8兆です。

2026-09-14 の投稿では、Grok 4.8 は 2.5兆パラメータでした。同じ日の別の投稿には、4.8 は目に見えて良くなる、4.9 はたぶん Astra と Fable のあたり、Grok 5 は今あるどれより上かもしれない、とあります。AGI にどれだけ近いかを聞かれて、届くのは Grok 5 だと答えています。

2026-11-10 の投稿には、4.8 は RL に入り、その週のうちに Grok Bot の利用者へ少しずつ出す、という話がありました。4.7 とは別物になる、とも書いています。同じ日のもう一つの投稿では Opus 5.5 を傑作と呼び、Grok 5 はそれを超えるはずだ、時期は 2 か月か 3 か月先かもしれない、と続けています。2026-11-17 の投稿には、4.8 は一般に出ていない、試しているのは社内だけだ、とあります。2026-11-19 の投稿には、4.8 の候補がいくつかあり、どれを広く出すかはまだ決めていない、とあります。

2026-01-06 の資金調達のページには、“Grok 5 is currently in training.” という一文が残っています。一方、12月の投稿で 3.6兆に付いている名前は Grok 3.6T で、Grok 5 の名前は出てきません。12月25日の投稿にも、5.0 の名前はありません。

## どうするか

今日使うモデルは Grok 4.7 です。月額の契約は 12月の投稿では変わりません。次に見る場所は二つです。一つはモデル一覧で、`grok-4.8` の行が増えたかを見ます。もう一つは SpaceXSI のニュースで、4.8 の発表が載ったかを見ます。ベータの日は、12月25日の投稿が「クリスマスのあとすぐに」と書いているだけです。12月18日の「来週」は、12月25日の投稿で別の予定に替わっています。

## 関連する TIPS

払う場所は、<a href="/tips/free-vs-supergrok/">Heavy を解約して入り直した</a>に書きました。今のモデルの単価と点は、<a href="/news/grok-4-7/">Grok 4.7 は一番ではない</a>にあります。チャットと Grok Bot と Grok Build の分け方は、<a href="/tips/bot-build-chat-map/">別の道具に分けた説明</a>にあります。

## よくある取り違え

- 「4.8 は、もう出ている」: 2026-12-25 のニュースとモデル一覧は Grok 4.7 までです。本人が書いたのは、少なくともベータをクリスマスのあとすぐに出す、です
- 「4.8 は、12月18日の 1.7兆のまま」: 2026-12-25 の投稿は、1.8兆の looped を 4.8 にすると書いています。1.7兆は loop しない方で、この投稿では 4.8 と呼んでいません
- 「4.9 は、3 週間後に出る」: その予定は 12月18日の投稿です。12月25日の投稿に 4.9 の名前はありません。1.8兆は 4.8 の方へ回っています
- 「3.6兆は Grok 5.0 で、約 20 日後にチャットへ出る」: 12月の投稿に 5.0 の名前はありません。約 20 日は、学習が終わるまでの話です。出す日ではありません
- 「4.8 は一番ではない、は今の文」: 一番ではない、は 12月18日に 1.7兆を 4.8 と呼んだときの文です。12月25日の投稿は、その文を繰り返していません
