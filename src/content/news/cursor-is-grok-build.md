---
title: Cursor のアプリは Grok Build。エディタと会話は続く
description: "2026-11-30 から、Cursor のデスクトップは Grok Build です。エディタと、今の会話と、他社のモデルは、そのまま使えます。ターミナル側は Cursor の仕組みで動きます。12月7日から、Slack や GitHub では @Build です。月額を変える文は、この発表にありません。"
published: "2026-12-03"
last_verified: "2026-12-03"
source_url:
  - https://grok.com/news/cursor-is-now-grok-build
  - https://x.com/build/status/2127470300136964424
  - https://x.com/build/status/2127470306210312323
  - https://forum.cursor.com/t/cursor-is-now-grok-build/179623
  - https://cursor.com/
  - https://cursor.com/blog/joining-spacex
  - https://docs.grok.com/build
  - https://grok.com/product/download
  - https://grok.com/pricing
  - https://grok.com/product/build
---

## 何が変わったか

2026-11-30、SpaceXSI は Cursor と、もともとあった Grok Build を、一つの名前にしました。発表は [Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build) です。ページの日付も 2026-11-30 です。

Cursor のデスクトップアプリは、Grok Build のデスクトップアプリです。ターミナルの Grok Build は、デスクトップと並べて使います。中では、Cursor のエージェントの仕組みが動きます。

<strong>エディタと、今の会話と、他社のモデルは、そのまま使えます。</strong>いちばん上の図に書いたのは、そのことです。

同じ日の [@build](https://x.com/build/status/2127470306210312323) は、ロゴは Cursor のまま、と書いています。原文は “keeping the Cursor logo.” です。ロゴの形は、下の製品ページの図で見られます。

<figure class="article-hero">
  <a href="https://grok.com/product/build" rel="external noopener">
    <img src="/tips/fig-cursor-build-ui.jpg" alt="薄い格子の上に、黒い立方体のロゴと、Usage dashboard の窓がある。窓には Build the usage dashboard. と、テスト 48 件、2 Files Changed と出ている" width="1280" height="672">
  </a>
  <figcaption>引用元は <a href="https://grok.com/product/build" rel="external noopener">2026-12-03 の Grok Build の製品ページ</a>です。立方体は Cursor のロゴです。2026-11-30 の投稿に、このロゴを残す、とあります。</figcaption>
</figure>

発表の動画には、Andrew Milich（Sr. Director, Product Engineering）と Michael Truell（Sr. VP, AI Software）が出ています。

<figure class="article-hero">
  <a href="https://grok.com/news/cursor-is-now-grok-build" rel="external noopener">
    <img src="/tips/fig-cursor-build-film.jpg" alt="机に向かう二人。左の字幕は Andrew Milich、Sr. Director, Product Engineering。右の字幕は Michael Truell、Sr. VP, AI Software。左の前にノート PC がある" width="1280" height="722">
  </a>
  <figcaption>引用元は <a href="https://grok.com/news/cursor-is-now-grok-build" rel="external noopener">2026-11-30 の発表の動画</a>です。左が Andrew Milich、右が Michael Truell です。</figcaption>
</figure>

## どの画面で使えて、いくら払うか

2026-12-03 の [cursor.com](https://cursor.com/) には “Cursor is now Grok Build.” と出ていました。ページのタイトルは、まだ Cursor でした。[cursor.com/pricing](https://cursor.com/pricing) は、[grok.com/pricing](https://grok.com/pricing) に転送されます。

アプリは [ダウンロードのページ](https://grok.com/product/download) から入れます。デスクトップの Grok Build は、macOS、Windows、Linux で使えます。2026-12-03 の [docs.grok.com/build](https://docs.grok.com/build) では、Agents Window がデスクトップのアプリで、ターミナルは `grok` コマンドです。

<div class="table-scroll">

| やりたいこと | 2026-12-03 の案内 |
|---|---|
| 今のエディタを開く | デスクトップの Grok Build。会話は残る |
| ターミナルで書く | `grok`。中は Cursor の仕組み |
| Slack で仕事を渡す | 12月7日から @Build |
| 他社のモデルを使う | 使える。Premium 以上では、別に払う |

</div>

2026-12-03 の [料金](https://grok.com/pricing) では、Free は月 <span class="num">$0</span> で、Grok Build の依頼に上限があります。Plus は月 <span class="num">$8</span> で Grok Build が付きます。Premium は月 <span class="num">$30</span> で、Grok Bot と、コードのレビューと、クラウドのエージェントと、自動化と、作ったものの公開が付きます。Super は月 <span class="num">$100</span>、Ultra は月 <span class="num">$200</span> です。使える量は、Plus と比べて Premium が <span class="num">4</span> 倍、Super が <span class="num">15</span> 倍、Ultra が <span class="num">50</span> 倍です。Premium、Super、Ultra では、Grok Build で他社のモデルを使う分を別に払います。税は別です。

この改名の発表には、月額を変える文はありません。上の金額は、2026-12-03 の料金ページのものです。払う場所の分け方は <a href="/tips/free-vs-supergrok/">Heavy を解約して入り直した</a>に書きました。

チャットと Bot と Build の分け方は、<a href="/tips/bot-build-chat-map/">チャット、Grok Bot、Grok Build は別の道具</a>に書きました。Bot から重い仕事を渡す手順は、<a href="/tips/bot-uses-build/">重い仕事は Grok Build に渡す</a>にあります。

## 公式が書いたこと

Agents Window を、一から書き直した、と発表にあります。読み込みが速く、使うメモリが少なく、反応の速さは <span class="num">3</span> 倍です。長い会話の切り替えは、以前は数秒かかることがあり、今はすぐ、と書いてあります。重い処理は別のところへ移し、画面の反応を先に返す、ともあります。この画面は、もう VS Code の中身を土台にしていません。何十、何百のエージェントを並べるための画面です。今はオープンベータで、これから数週間で広く配る、とあります。Web の Grok Build も、同じ土台です。ブラウザでも、クラウドのエージェントと Projects が動きます。2026-08-19 の会話の中の Build を指す文ではありません。

同じ日の X の [最初の投稿](https://x.com/build/status/2127470300136964424) には、別の数字があります。原文は “It’s 3-10x faster and uses less memory.” です。3 倍から 10 倍速く、使うメモリも少ない、という意味です。発表本文の 3 倍は、Agents Window の反応です。二つの数字は、混ぜません。

書き直しそのものは、Grok Build の Projects でやった、とあります。少人数で、何か月もかかる見込みだった作業を数週間で終えた、と書いてあります。人数は、発表にありません。

発表は、この週までに加えた機能も挙げています。

Projects では、複数の人が同じ場所でエージェントと仕事をします。Apps では、作ったものを URL で配れます。Agents SDK を使うと、Grok Build と同じ仕組みの上に、自分のエージェントを作れます。Computer use では、エージェントが自分のマシンでもクラウドでも、デスクトップのアプリを操作して画面を確かめます。SSH のエージェントは、ノート PC を閉じても動き続けます。

ターミナルで Cursor のコマンドを使っていた人が困らないように、発表は次のことを挙げています。Anthropic、Google、オープンなモデルを、その場で使えます。大きな仕事は分けて、何百ものエージェントが並行して進め、結果を一つの報告にまとめます。セッションの内容は次のセッションへ渡ります。エージェント同士はメッセージを送れます。ノート PC で始めたセッションは、Grok Build のスマホアプリから続けられます。コマンドの実行と、ファイルの変更と、テストは、そのあいだも自分のマシンで動きます。`/import-claude` で Claude Code の設定を移せます。`/resume-claude` と `/resume-codex` で、前のセッションを続けられます。

12月7日から、Slack、GitHub、Linear、Jira、その他のアプリで `@Cursor` と書いていた人は、`@Build` にします。`agent` を呼ぶコマンドと API は、書き換えなくても動きます。

発表は、名前をこう分けています。Grok はチャットです。Grok Build は、開発者と会社のチーム向けのコーディングです。Grok Bot は、デスクワークを任せる相手です。Grok API は、声や画像などを扱う開発者向けです。Grok Origin は、エージェント向けのコードの置き場です。

8月に、SpaceX による Cursor の買収が完了した、とこの発表にあります。Cursor 側の記事は [2026-08-14 の Cursor is now a part of SpaceX](https://cursor.com/blog/joining-spacex) です。金額は、この二つのページにはありません。

発表には先の予定もあります。2027 年に計算用の設備を 10 GW 増やし、Starmind という衛星を出す、という予定です。今のアプリの話ではありません。

同じ内容は、Cursor のフォーラムにもあります。[Colin の 2026-11-30 の投稿](https://forum.cursor.com/t/cursor-is-now-grok-build/179623) です。

## 前に言っていたこと

2026-10-12 の The X Subscription では、Grok と Cursor と X が一つの月額になりました。そのメモは <a href="/news/x-subscription/">新規の有料は一つの契約</a> に書きました。2026-12-03 の料金ページは、その契約の名前のままで、コーディングの欄が Grok Build になっています。

このサイトでは、Grok Build をターミナルの grok と、会話の中の Build に分けていました。2026-08-19 の発表では、会話の中の Build が全プランの Web とスマホに出た、とあります。2026-11-30 の発表を読んでも、会話の中の Build がデスクトップと同じ画面かどうかは分かりません。場所の分け方は <a href="/tips/bot-build-chat-map/">チャット、Grok Bot、Grok Build は別の道具</a> に、日付を足して残しました。

## どうするか

今まで Cursor のアプリで書いていた人は、Grok Build のデスクトップを開きます。エディタと、今の会話は残ります。ロゴも、投稿のとおり Cursor のままです。

Slack や GitHub で `@Cursor` と書いているチームは、12月7日から `@Build` にします。`agent` を呼ぶ自動化は、書き換えなくて済みます。

ターミナルで書く人は、`grok` コマンドをそのまま使います。2026-12-03 の案内でも、コマンドは `grok` です。中の仕組みは、Cursor のエージェントです。

会話の中でサイトを作る Build と、このデスクトップは、このサイトでは別の画面として扱います。他社のモデルを Grok Build で使う分は、Premium 以上では別に払います。金額は、自分の料金画面で見てください。

## 関連する TIPS

場所の分け方は、<a href="/tips/bot-build-chat-map/">チャット、Grok Bot、Grok Build は別の道具</a>にあります。どこで契約するかは、<a href="/tips/free-vs-supergrok/">Heavy を解約して入り直した</a>に書きました。Bot から渡す手順は、<a href="/tips/bot-uses-build/">重い仕事は Grok Build に渡す</a>にあります。

## よくある取り違え

- 「Cursor は終わって、アプリも消えた」: 2026-11-30 から、デスクトップの名前は Grok Build です。エディタと、今の会話と、他社のモデルは残ります
- 「速さが 10 倍になった、と発表本文にある」: 発表本文の 3 倍は、Agents Window の反応です。3 倍から 10 倍は、同じ日の X の投稿の数字です
- 「@Cursor は今日から使えない」: 切り替えの日は 12月7日です。`agent` を呼ぶコマンドと API は、書き換えなくても動きます
- 「ターミナルも、会話の中の Build も、デスクトップも、同じ画面」: 2026-11-30 の発表が一つの名前にしたのは、デスクトップとターミナルです。2026-08-19 の会話の中の Build が同じ画面かどうかは、この発表では分かりません
- 「この日に月額が変わった」: 改名の発表に、月額を変える文はありません。金額は 2026-12-03 の料金ページのものです
