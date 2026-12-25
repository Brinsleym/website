---
date: 2026-12-25
title: "MuseScoreで減字譜を書く"
blog_tags: [behind the scenes]
subtitle: "古琴のための無料プラグインとフォント"
image: '/static/images/jianzipu-1.webp'
description: "古琴の減字譜を書くためのMuseScoreプラグインとフォントを作った理由。"
seo:
  page_description: "森沢淋（Brinsley Morrison）が制作した、MuseScore Studio 4で古琴の減字譜を書くための無料プラグインJianzipu Notationと、専用の筆書体フォントを紹介します。"
---

[Jianzipu Notation](https://jianzipu.brinsleymorrison.com)は、私がMuseScore Studio 4のために作った無料のプラグインです。古琴の楽譜である減字譜（げんじふ）をMuseScoreで書けるようになり、専用のフォントも付いています。

古琴は七本の弦を持つ中国の琴です。減字譜では、どの弦をどう弾き、左手でどこを押さえるかを一つの文字にまとめて書きます。下の文字は、左手の親指で七徽六分を押さえ、右手の中指で三弦を内側へ弾くという意味です。音の長さは書かれていないので、現代の楽譜では五線譜の下に減字を並べます。

![減字の成り立ち。左手の親指、七徽六分、中指で内側へ、三弦](/static/images/jianzipu-character-ja.webp)

## 作った理由

減字譜には、標準化された書き方がありませんでした。使う記号も、その形も、本によって違います。Unicodeにも入っていないため、コンピューターで減字をどう保存するかという取り決めもありません。[2019年に出されたUnicodeへの追加提案](https://unicode.org/wg2/docs/n5041-Jianzi.pdf)によると、出版社は画像を貼り付けたり、手書きをスキャンしたり、本ごとに文字を描き直したりしているそうです。

業界標準の楽譜作成ソフトも役に立ちませんでした。SibeliusもDoricoもMuseScoreも、ギターのタブ譜は書けるのに、古琴のための機能はありません。標準と呼べるフォントさえありませんでした。

MuseScore 3用には、Frank Lengさんの[Guqin JianZiPu Editor](https://github.com/franklenglw/Guqin)というプラグインがありました。まずこれをMuseScore 4で動くようにして、その後で全体を作り直しました。トリルや強弱記号と同じように、出来上がった減字をそのまま音符にドラッグしたかったからです。コードを入力することも、目にすることもありません。

## 使い方

MuseScoreの左側に減字譜のパレットが加わります。一番上に一弦から七弦まで、その下によく使う奏法が並びます。音符に置くと文字の下にポップアップが開き、右手の奏法、左手の指、押さえる位置を選べます。強弱記号のポップアップとよく似た形です。同じ段の減字は高さがそろい、場所が足りなければ小節の幅が広がります。

![左に減字譜のパレット、減字の下にポップアップが開いているMuseScoreの画面](/static/images/jianzipu-popup.webp)

画像の楽譜は、阮籍の作と伝えられる『酒狂』です。減字は1425年の『神奇秘譜』に、リズムは姚丙炎の版に従っています。

## フォント

減字はいくつかの部品を組み合わせた文字です。組み合わせは何百万通りもあるので、一つずつ描くわけにはいきません。最初は部品が重なったり、近すぎたりしていました。そこで、きちんと印刷された古琴譜のページを写真に撮り、それを見ながら間隔を直しました。配置は良くなったものの、線は硬く、子どもが書いた漢字のようでした。今の筆の線になるまで、さらに何度も直しています。

![練習帳の赤いマス目に入った四つの減字](/static/images/jianzipu-font.webp)

フォントの名前はJianzipu Kaiです。約4,000個の図形が入っていて、指、位置、奏法、弦が互いに触れないように組み合わされます。筆の線は、台湾のデジタル発展省が公開しているTW-Kai（全字庫正楷體）から取りました。LibreOfficeやウェブページなど、MuseScore以外でも使えます。このページの一番上の本は3Dレンダリングで、紙面はJianzipu Kaiで組んだものです。

## 試してみる

ポップアップは、インストールしなくても[サイト](https://jianzipu.brinsleymorrison.com)（英語・中国語）で試せます。プラグインにはWindows用のインストーラーがあり、MuseScore Studio 4.7以降が必要です。[プラグイン](https://github.com/Brinsleym/jianzipu-musescore4-plugin)と[フォント](https://github.com/Brinsleym/jianzipu-kai-font)はGitHubで公開しています。

制作にはAIを使い、コードとフォントを描くスクリプトはClaudeが書きました。減字を表す短い綴りは、Yijun Huさんが[Noto Qin Jianzipu](https://github.com/Adrakaris/guqin-jianzipu-font)フォントのために決めたものです。間違っている文字や足りない文字があれば、[issue](https://github.com/Brinsleym/jianzipu-musescore4-plugin/issues/new/choose)で知らせてください。印刷された譜面の写真があると助かります。
