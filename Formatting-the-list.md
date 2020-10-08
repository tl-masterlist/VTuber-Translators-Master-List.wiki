# Markdown
This is what we use. If you don't know how Markdown works, I suggest you learn it! [Here's a handy cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

# List order
Latin alphabetical (ignoring diacritics) in ascending order is preferred (A-Z). Due to the audience of this list, we opt to romanize kana before sorting if no English translation is available but retain channel names as is.  
Example: Alice, <abbr title="Baba">ババ</abbr>, <abbr title="Coco">ココ</abbr>, <abbr title="Dmitry">Дми́трий</abbr>, Ëve, Frank, Gomenasorry Subs, <abbr title="Haachama">はあちゃま</abbr> Simp, Ivan, Judy, <abbr title="Kusa Subs">草 Subs</abbr>,  and so on.

# Items on list
<details>
  <summary>Spoiler styled</summary>
  So the list doesn't get too long
</details>

**Code:**  
<pre><code>&#x3C;details&#x3E;
  &#x3C;summary&#x3E;Spoiler styled&#x3C;/summary&#x3E;
  So the list doesn&#x27;t get too long
&#x3C;/details&#x3E;</code></pre>
**Learn more:**  
[Using &#x3C;details&#x3E; in GitHub](https://gist.github.com/ericclemmons/b146fe5da72ca1f706b2ef72a20ac39d)  
[&#x3C;details&#x3E;: The Details disclosure element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details)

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
<pre><code> [![Thumbnail](http://img.youtube.com/vi/_L2DsyL06rI/0.jpg)  5 Minutes of Sleepy Matsuri](http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI)  | [![Thumbnail](http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg)  Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)](http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY)  | [![Thumbnail](http://img.youtube.com/vi/H36RgkED4ow/0.jpg)  Natsuiro Matsuri – Heart Attack Warning](http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow)  |
 ---|---|---</code></pre>

</details>

<details>
<summary>This format scales horizontally. It doesn't make the list long, but it doesn't look so good with more than 3 thumbnails. Also thumbnail gets squished if title is short.</summary>

<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>short title</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br /><b>a very very very long title that stretches longer than the image</b></a> |
---|---|---|---

**Code:**
<pre><code> &#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=_L2DsyL06rI&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/_L2DsyL06rI/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;short title&#x3C;/b&#x3E;&#x3C;/a&#x3E; | &#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=HgRdK_pVUTY&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;Natsuiro Matsuri &#x2013; 500k Subs Celebration (FULLY TRANSLATED)&#x3C;/b&#x3E;&#x3C;/a&#x3E; | &#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=H36RgkED4ow&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/H36RgkED4ow/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;Natsuiro Matsuri &#x2013; Heart Attack Warning&#x3C;/b&#x3E;&#x3C;/a&#x3E; |  &#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=_L2DsyL06rI&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/_L2DsyL06rI/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;short title&#x3C;/b&#x3E;&#x3C;/a&#x3E; |
 ---|---|---|---</code></pre>

</details>
<details>
<summary>This format scales vertically. It can be generated with ease.</summary>

|Content examples|
|:---|
<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>5 Minutes of Sleepy Matsuri</b></a> | 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a> | 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | 

**Code:**
<pre><code>|Content examples|
|:---|
&#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=_L2DsyL06rI&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/_L2DsyL06rI/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;5 Minutes of Sleepy Matsuri&#x3C;/b&#x3E;&#x3C;/a&#x3E; | 
&#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=HgRdK_pVUTY&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;Natsuiro Matsuri &#x2013; 500k Subs Celebration (FULLY TRANSLATED)&#x3C;/b&#x3E;&#x3C;/a&#x3E; | 
&#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=H36RgkED4ow&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/H36RgkED4ow/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;Natsuiro Matsuri &#x2013; Heart Attack Warning&#x3C;/b&#x3E;&#x3C;/a&#x3E; | 
</code></pre>
</details>
<details>
<summary>This format is a compromise, but the code is ugly and a hassle to adjust format. It's jank code, you'll just confuse the table part, let's not use this.</summary>

|||
|:---|:---
<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>5 Minutes of Sleepy Matsuri</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a> | 
<a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | 

**Code:**
<pre><code>|||
|:---|:---
&#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=_L2DsyL06rI&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/_L2DsyL06rI/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;5 Minutes of Sleepy Matsuri&#x3C;/b&#x3E;&#x3C;/a&#x3E; | &#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=HgRdK_pVUTY&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;Natsuiro Matsuri &#x2013; 500k Subs Celebration (FULLY TRANSLATED)&#x3C;/b&#x3E;&#x3C;/a&#x3E; | 
&#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=H36RgkED4ow&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/H36RgkED4ow/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;Natsuiro Matsuri &#x2013; Heart Attack Warning&#x3C;/b&#x3E;&#x3C;/a&#x3E; | </code></pre>

#### Alternative format:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=_L2DsyL06rI" target="_blank"><img src="http://img.youtube.com/vi/_L2DsyL06rI/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>5 Minutes of Sleepy Matsuri</b></a> | <a href="http://www.youtube.com/watch?feature=player_embedded&v=HgRdK_pVUTY" target="_blank"><img src="http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – 500k Subs Celebration (FULLY TRANSLATED)</b></a>
|:---|:---
<a href="http://www.youtube.com/watch?feature=player_embedded&v=H36RgkED4ow" target="_blank"><img src="http://img.youtube.com/vi/H36RgkED4ow/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>Natsuiro Matsuri – Heart Attack Warning</b></a> | 

**Code:**
<pre><code>&#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=_L2DsyL06rI&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/_L2DsyL06rI/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;5 Minutes of Sleepy Matsuri&#x3C;/b&#x3E;&#x3C;/a&#x3E; | &#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=HgRdK_pVUTY&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;Natsuiro Matsuri &#x2013; 500k Subs Celebration (FULLY TRANSLATED)&#x3C;/b&#x3E;&#x3C;/a&#x3E;
|:---|:---
&#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=H36RgkED4ow&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/H36RgkED4ow/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;Natsuiro Matsuri &#x2013; Heart Attack Warning&#x3C;/b&#x3E;&#x3C;/a&#x3E; | </code></pre>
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
<pre><code>&#x3C;table&#x3E;
  &#x3C;tr&#x3E;
    &#x3C;td&#x3E;&#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=_L2DsyL06rI&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/_L2DsyL06rI/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;5 Minutes of Sleepy Matsuri&#x3C;/b&#x3E;&#x3C;/a&#x3E;&#x3C;/td&#x3E;  
    &#x3C;td&#x3E;&#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=HgRdK_pVUTY&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/HgRdK_pVUTY/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;Natsuiro Matsuri &#x2013; 500k Subs Celebration (FULLY TRANSLATED)&#x3C;/b&#x3E;&#x3C;/a&#x3E;&#x3C;/td&#x3E;  
    &#x3C;td&#x3E;&#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=H36RgkED4ow&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/H36RgkED4ow/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;Natsuiro Matsuri &#x2013; Heart Attack Warning&#x3C;/b&#x3E;&#x3C;/a&#x3E;&#x3C;/td&#x3E; 
  &#x3C;/tr&#x3E;
&#x3C;/table&#x3E;</code></pre>

**Usage with regex:**  
<pre><code>&#x3C;table&#x3E;
  &#x3C;tr&#x3E;
    # paste here
  &#x3C;/tr&#x3E;
&#x3C;/table&#x3E;
</code></pre>  
**Target:**  
<pre><code>    &#x3C;td&#x3E;&#x3C;a href=&#x22;http://www.youtube.com/watch?feature=player_embedded&#x26;v=$2&#x22; target=&#x22;_blank&#x22;&#x3E;&#x3C;img src=&#x22;http://img.youtube.com/vi/$2/0.jpg&#x22; alt=&#x22;Thumbnail&#x22; width=&#x22;240&#x22; height=&#x22;180&#x22; border=&#x22;10&#x22; /&#x3E;&#x3C;br&#x3E;&#x3C;b&#x3E;$1&#x3C;/b&#x3E;&#x3C;/a&#x3E;&#x3C;/td&#x3E;  \n</code></pre>
</details>



## Using regex to generate thumbnails
You can try to generate the plain format on this page: [https://regexr.com/5dge3](https://regexr.com/5dge3)  
Just copy and paste the "Link to content examples" section. If error occurs (250ms timeout) just refresh the page.  

**Sample text:**  
<pre>[link 1](https://www.youtube.com/watch?v=12345678901)  
[link 2](https://www.youtube.com/watch?v=12345678902)
[link 3](https://www.youtube.com/watch?v=12345678903)  </pre>
**Lookup expression:**  
~~`\[(.*)\]\(.+\/(?:[\w\-]+\?v=|embed\/|v\/)?([\w\-]{11}).*\)`~~ (less accurate but faster)  
`\[(.+?)\]\((?:(?:https?:)?\/\/)?(?:(?:www|m)\.)?(?:youtube\.com|youtu.be)\/(?:[\w\-]+\?v=|embed\/|v\/)?([\w\-]{11})(?:\S+)?\)`  
**Target:**  
`<a href="http://www.youtube.com/watch?feature=player_embedded&v=$2" target="_blank"><img src="http://img.youtube.com/vi/$2/0.jpg" alt="Thumbnail" width="240" height="180" border="10" /><br><b>$1</b></a>  \n`  

`$1` refers to original URL text (video title). `$2` refers to YouTube video ID


# Table of Contents
We don't really need to edit this, but just in case use [this generator here](https://ecotrust-canada.github.io/markdown-toc/). It converts headers into points on a TOC.
