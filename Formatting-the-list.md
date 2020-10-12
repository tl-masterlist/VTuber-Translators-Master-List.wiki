# Markdown
This is what we use. If you don't know how Markdown works, I suggest you learn it! [Here's a handy cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

# Template
This is the template, let's stick to it.
```markdown
<details>
 <summary>ISSUE NAME HERE</summary>  // e.g. [JP-EN]Default TL Channel
 
 ![Channel picture](link-to-channel-picture) // use copy image address
 
// paste issue content here
// Tip: you can "quote reply" an issue then remove the blockquote 
// (select the quoted part and click on "Insert a quote". It will remove the blockquote)
// Remove "thumbs up/down to vote" section
// Then add thumbnails generated from regex (see below)

* **[Link to discussion](PASTE-ISSUE-LINK-HERE)** 
// e.g. https://github.com/tl-masterlist/VTuber-Translators-Master-List/issues/0

</details>
```
Last but not least, delete commented sections and most importantly **preview your changes!** Avoid unnecessary commits for typos and misformatted entries.

# List order
**The order of the list does not represent any ranking whatsoever.**

Categorized by languages supported, the order is based on number of VTubers speaking mentioned language based on number of pages in [Virtual YouTuber Wiki categories](https://virtualyoutuber.fandom.com/wiki/Special:Categories). Hopefully it would also represent the distribution of languages supported by translators better. (Feedbacks are also appreciated!)  
1. Multilingual
2. JP-EN
3. ID-EN
4. CN-EN
5. KR-EN
6. Others

Each category is sorted by **latin alphabetical (ignoring diacritics) in ascending order (A-Z) of translator/channel names**. Due to the audience of this list, we opt to romanize <abbr title="Japanese letters">kana</abbr> before sorting if no English translation is available but retain channel names as is.  
Example: Alice, <abbr title="Baba">ババ</abbr>, <abbr title="Coco">ココ</abbr>, <abbr title="Dmitry">Дми́трий</abbr>, Ëve, Frank, Gomenasorry Subs, <abbr title="Haachama">はあちゃま</abbr> Simp, Ivan, Judy, <abbr title="Kusa Subs">草 Subs</abbr>,  and so on.

# Collapsible items
<details>
  <summary>Collapsible</summary>
  So the list doesn't get too long
</details>

**Code:**  
```markdown
<details>
  <summary>Collapsible</summary>
  So the list doesn't get too long
</details>
```

**Learn more:**  
[Using \<details\> in GitHub](https://gist.github.com/ericclemmons/b146fe5da72ca1f706b2ef72a20ac39d)  
[\<details\>: The Details disclosure element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details)

Make sure to add line breaks properly otherwise your text format might bork.

# Thumbnails
YouTube embed doesn't work on GitHub, so alternatively you can put an image of the video thumbnail and link the video. These are options to consider, once decided we will adhere to one of these formats.

<details>
<summary>This format is plain simple. It's what's already in use right now.</summary>

<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>5 Minutes of Sleepy Matsuri</b></a>  

<a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a>  

<a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – Heart Attack Warning</b></a>  

See [Using regex to generate thumbnails](#using-regex-to-generate-thumbnails) for code.

</details>  

**The rest of these formats use [Tables](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#tables):**  

<details>
<summary>This format scales horizontally and uses pure markdown. It doesn't let us scale images manually so it defaults to auto size. Also not very user friendly as a small mistake would not render the table.</summary>

 [![Thumbnail](http://img.youtube.com/vi/_L2DsyL06rI/0.jpg)  5 Minutes of Sleepy Matsuri](http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI)  | [![Thumbnail](http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg)  Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)](http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY)  | [![Thumbnail](http://img.youtube.com/vi/H36RgkED4ow/0.jpg)  Natsuiro Matsuri – Heart Attack Warning](http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow)  |
|---|---|---

**Code:**
```markdown
 [![Thumbnail](http://img.youtube.com/vi/_L2DsyL06rI/0.jpg)  5 Minutes of Sleepy Matsuri](http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI)  | [![Thumbnail](http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg)  Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)](http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY)  | [![Thumbnail](http://img.youtube.com/vi/H36RgkED4ow/0.jpg)  Natsuiro Matsuri – Heart Attack Warning](http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow)  |
|---|---|---
```

</details>

<details>
<summary>This format scales horizontally. It doesn't make the list long, but it doesn't look so good with more than 3 thumbnails. Also thumbnail gets squished if title is short.</summary>

<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>short title</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>a very very very long title that stretches longer than the image</b></a> |
---|---|---|---

**Code:**
```markdown
<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>short title</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>a very very very long title that stretches longer than the image</b></a> |
---|---|---|---
```

</details>
<details>
<summary>This format scales vertically. It can be generated with ease.</summary>

|Content examples|
|:---|
<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>5 Minutes of Sleepy Matsuri</b></a> | 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a> | 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | 

**Code:**
```markdown
|Content examples|
|:---|
<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>5 Minutes of Sleepy Matsuri</b></a> | 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a> | 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | 
```
</details>
<details>
<summary>This format is a compromise, but the code is ugly and a hassle to adjust format. It's jank code, you'll just confuse the table part, let's not use this.</summary>

|||
|:---|:---
<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>5 Minutes of Sleepy Matsuri</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a> | 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | 

**Code:**
```markdown
|||
|:---|:---
<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>5 Minutes of Sleepy Matsuri</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a> | 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | 
```
#### Alternative format:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>5 Minutes of Sleepy Matsuri</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a>
|:---|:---
<a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | 

**Code:**
```markdown

<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>5 Minutes of Sleepy Matsuri</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a>
|:---|:---
<a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | 

```
</details>

<details>
  <summary>This format uses HTML &#x3C;table&#x3E tag. It is also easily generated/scalable but it's not markdown. GitHub doesn't allow defining styles but the code does look much cleaner.</summary>
<table>
  <tr>
    <td><a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>5 Minutes of Sleepy Matsuri</b></a></td>  
    <td><a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a></td>  
    <td><a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>Natsuiro Matsuri – Heart Attack Warning</b></a></td> 
  </tr>
</table>

**Code:**  
```html
<table>
  <tr>
    <td><a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>5 Minutes of Sleepy Matsuri</b></a></td>  
    <td><a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a></td>  
    <td><a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>Natsuiro Matsuri – Heart Attack Warning</b></a></td> 
  </tr>
</table>
```
**Usage with regex:**  
```html
<table>
  <tr>
    # paste here
  </tr>
</table>
```
**Target:**  
```
    <td><a href="http://www.youtube.com/watch?feature=player_embedded&v=$2" target="_blank"><img src="http://img.youtube.com/vi/$2/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>$1</b></a></td>  \n
```
</details>


## Using regex to generate thumbnails
You can try to generate the plain format on this page: [https://regexr.com/5dge3](https://regexr.com/5dge3)  
Just copy and paste the "Link to content examples" section. If error occurs (250ms timeout) just refresh the page.  

**Sample text:**  
```markdown
[link 1](https://www.youtube.com/watch?v=12345678901)  
[link 2](https://www.youtube.com/watch?v=12345678902)
[link 3](https://www.youtube.com/watch?v=12345678903)  
```
**Lookup expression:**  
~~`\[(.*)\]\(.+\/(?:[\w\-]+\?v=|embed\/|v\/)?([\w\-]{11}).*\)`~~ (less accurate but faster)  

Alternative:  
```
\[(.+?)\]\((?:(?:https?:)?\/\/)?(?:(?:www|m)\.)?(?:youtube\.com|youtu.be)\/(?:[\w\-]+\?v=|embed\/|v\/)?([\w\-]{11})(?:\S+)?\)
```
**Target:**  
```html
<a href="http://www.youtube.com/watch?feature=player_embedded&v=$2" target="_blank"><img src="http://img.youtube.com/vi/$2/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>$1</b></a>  \n
```  

`$1` refers to original URL text (video title). `$2` refers to YouTube video ID


# Table of Contents
We don't really need to edit this, but just in case use [this generator here](https://ecotrust-canada.github.io/markdown-toc/). It converts headers into points on a TOC.

# Committing changes
Please reference the issue of the item you added (write an issue reference like this "[#5](https://github.com/tl-masterlist/VTuber-Translators-Master-List/issues/5)" in commit message). Only add one item for each commit/pull request.
