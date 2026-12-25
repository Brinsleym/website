---
date: 2026-12-25
title: "Writing Guqin Tablature in MuseScore"
blog_tags: [behind the scenes]
subtitle: "A free plugin and font for jianzipu"
image: '/static/images/jianzipu-1.webp'
description: "Why I made a MuseScore plugin and a font for jianzipu, the tablature of the guqin."
seo:
  page_description: "Brinsley Morrison on making Jianzipu Notation, a free MuseScore Studio 4 plugin and brush font for jianzipu (古琴减字谱), the tablature of the guqin."
---

[Jianzipu Notation](https://jianzipu.brinsleymorrison.com) is a free plugin I made for MuseScore Studio 4. It lets you write jianzipu (减字谱), the tablature of the guqin, and it comes with its own font.

The guqin is a Chinese zither with seven strings. Its tablature packs a whole instruction into one character: which string to pluck and how, and where the left hand stops it. The one below tells you to pluck string 3 inward with the middle finger, while the left thumb holds it down between the seventh and eighth of the dots along the edge. The character doesn't say how long its note lasts, which is why modern editions print the characters under a staff.

![The parts of one jianzipu character: left thumb, hui 7 and 6 tenths, middle finger inward, string 3](/static/images/jianzipu-character-en.webp)

## Why I made it

There wasn't any standardized way to write jianzipu. Books differ in which signs they use and how they draw them. The characters aren't in Unicode either, so computers have no agreed way to store one. A [2019 proposal to add them](https://unicode.org/wg2/docs/n5041-Jianzi.pdf) describes how publishers get by: they paste in images, scan handwriting or draw the characters again for each book.

The industry standard notation programs were no help. Sibelius, Dorico and MuseScore can all do guitar tablature, but none of them had any functionality for guqin. There wasn't even a standard font.

Frank Leng had written a plugin for MuseScore 3, the [Guqin JianZiPu Editor](https://github.com/franklenglw/Guqin), so I started by getting that to run in MuseScore 4. Then I redid the whole thing, because I wanted to drag finished characters onto notes, the way you would with a trill or a dynamic, and never have to type a code or look at one.

## Using it

The characters have their own palette in MuseScore's side panel, with the seven strings at the top and the common techniques below them. When you put one on a note, a popup opens under it, much like the one MuseScore has for dynamics. That's where you choose the right-hand technique, the left-hand finger and its position. Characters on the same line stay level, and a bar gets wider if they need more room.

![MuseScore with the jianzipu palette on the left and the popup open under a character](/static/images/jianzipu-popup.webp)

The score in the picture is *Jiu Kuang* (酒狂, "Wine Mad"), which is attributed to Ruan Ji. The characters follow *Shenqi Mipu* (神奇秘谱), a handbook from 1425, and the rhythm follows Yao Bingyan's version.

## The font

A jianzipu character is put together from parts, and there are millions of possible combinations, so drawing them one by one was out of the question. At first the parts overlapped or sat too close together. I photographed pages from professionally printed guqin scores and used those to work out the spacing. That fixed the layout, but the strokes were so blocky that they looked like a child's attempt at writing Chinese, and it took many more rounds to get to the brush strokes it has now.

![Four characters in the font, in the red squares of a copybook](/static/images/jianzipu-font.webp)

The font is called Jianzipu Kai. It has about 4,000 drawings, and combines them so that the finger, position, technique and string share one square without touching. The strokes come from TW-Kai, a font published by Taiwan's Ministry of Digital Affairs. It works outside MuseScore too, for example in LibreOffice or on a web page. The book at the top of this page is a 3D render, and its pages are set in Jianzipu Kai.

## Try it

You can try the popup [on the website](https://jianzipu.brinsleymorrison.com) without installing anything. The plugin has an installer for Windows and needs MuseScore Studio 4.7 or later. Both [the plugin](https://github.com/Brinsleym/jianzipu-musescore4-plugin) and [the font](https://github.com/Brinsleym/jianzipu-kai-font) are on GitHub.

I made them with the help of AI: Claude wrote the code and the scripts that draw the font. The short spellings behind the characters are Yijun Hu's, from the [Noto Qin Jianzipu](https://github.com/Adrakaris/guqin-jianzipu-font) font. If a character is wrong or missing, please [open an issue](https://github.com/Brinsleym/jianzipu-musescore4-plugin/issues/new/choose). A photo of the printed notation helps a lot.
