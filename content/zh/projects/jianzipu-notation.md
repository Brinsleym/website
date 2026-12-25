---
date: 2026-12-25
title: "在MuseScore里写古琴减字谱"
blog_tags: [behind the scenes]
subtitle: "免费的减字谱插件和字体"
image: '/static/images/jianzipu-1.webp'
description: "我为什么给MuseScore做了一个减字谱插件，还做了一款减字谱字体。"
seo:
  page_description: "布林斯利（Brinsley Morrison）介绍他制作的Jianzipu Notation：在MuseScore Studio 4里写古琴减字谱的免费插件，以及配套的减字谱楷体字体。"
---

[Jianzipu Notation](https://jianzipu.brinsleymorrison.com/zh)是我给MuseScore Studio 4做的免费插件。装上以后就能在MuseScore里写古琴减字谱，字体也是专门做的。

古琴有七根弦，减字谱用一个字写清楚一个音怎么弹：弹哪根弦，右手用什么指法，左手按在哪里。下面这个字的意思是，左手大指按在七徽六分，右手中指勾三弦。至于这个音有多长，字里看不出来，所以现在的琴谱常把减字排在五线谱下面。

![一个减字的组成：左手大指，七徽六分，右手中指勾，三弦](/static/images/jianzipu-character-zh.webp)

## 为什么要做

减字谱一直没有统一的写法。每本书收的符号不一样，画法也有出入。Unicode里没有减字，所以减字在电脑里该怎么存，也没有一个标准。2019年有人[提议把减字收进Unicode](https://unicode.org/wg2/docs/n5041-Jianzi.pdf)，里面讲到出版社平时怎么应付：贴图片，扫描手写稿，或者每出一本书就重新画一遍字。

业内通用的打谱软件也帮不上忙。Sibelius、Dorico和MuseScore都能写吉他六线谱，但都没有古琴的功能，连一款标准的减字谱字体也找不到。

Frank Leng给MuseScore 3写过一个插件，叫[Guqin JianZiPu Editor](https://github.com/franklenglw/Guqin)。我先让它在MuseScore 4里跑起来，后来又整个重做了一遍，因为我想像加颤音和力度记号那样，把写好的减字直接拖到音符上，不用输入代码，也看不到代码。

## 怎么用

减字在MuseScore左侧有自己的面板，最上面是一到七弦，下面是常用指法。把字放到音符上，下面会打开一个弹窗，跟MuseScore的力度弹窗差不多，右手指法、左手手指和徽位都在里面选。同一行的减字高低一致，位置不够时小节会自动变宽。

![MuseScore界面，左边是减字谱面板，一个减字下面开着弹窗](/static/images/jianzipu-popup.webp)

图里的谱子是《酒狂》，相传为阮籍所作。减字依据1425年的《神奇秘谱》，节奏依据姚丙炎的打谱。

## 字体

减字由几个部件拼成，组合起来有几百万种，不可能一个一个去画。刚开始，部件经常叠在一起或者挤得太近，我就拍了几页专业印刷的琴谱，照着调整间距。布局对了以后，笔画还是很生硬，像小孩子学写字，又反复改了很多遍，才有了现在的毛笔笔画。

![红色练字格里的四个减字，用这款字体写成](/static/images/jianzipu-font.webp)

这款字体叫Jianzipu Kai，里面有大约四千个图块，拼成一个字的时候，左手手指、徽位、指法和弦数互不相碰。笔画取自台湾数位发展部的TW-Kai（全字庫正楷體）。不用MuseScore也能用它，比如在LibreOffice里或者网页上。本文开头那本书是三维渲染图，书页上的字就是用Jianzipu Kai排的。

## 试一试

不用安装，在[插件的网站](https://jianzipu.brinsleymorrison.com/zh)上就能试用弹窗。插件有Windows的安装程序，需要MuseScore Studio 4.7或更高版本。[插件](https://github.com/Brinsleym/jianzipu-musescore4-plugin/blob/main/README.zh-CN.md)和[字体](https://github.com/Brinsleym/jianzipu-kai-font/blob/main/README.zh-CN.md)都放在GitHub上。

制作时用了AI，代码和画字体的脚本是Claude写的。减字背后的拼写沿用了Yijun Hu给[Noto Qin Jianzipu](https://github.com/Adrakaris/guqin-jianzipu-font)字体定的那一套。如果发现哪个减字不对，或者缺了哪个，请[提一个issue](https://github.com/Brinsleym/jianzipu-musescore4-plugin/issues/new/choose)，最好附上一张琴谱的照片。
