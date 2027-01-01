[![made-with-Markdown](https://img.shields.io/badge/Made%20with-Markdown-1f425f.svg)](http://commonmark.org)
# <mark>Markdown</mark>-on-Git :octocat: &larr;&thinsp; &Hscr;ands-on experience <sup>😹</sup>

<p align="right"><b>&ndash;</b>&nbsp;What is the difference between<br />a <i>markdown</i> newbie and an expert?<br /><b>&ndash;</b>&nbsp;Half an hour.</p>

<sub><sub>[![Markdown](https://img.shields.io/badge/Markdown-%23000000.svg?logo=markdown&logoColor=white)](#)</sub></sub> is lightweight to learn and use, with plenty of guides and cheat sheets for advanced techniques.

Despite building it in and assigning it the primary role in documentation, <sub><sub>[![GitHub](https://img.shields.io/badge/GitHub-%23121011.svg?logo=github&logoColor=white)](#)</sub></sub> itself doesn't render its site in _markdown_ or a flavor. &mdash; This markup and its dialects were never planned to provide rich content.

<table align="center"><tr></tr><tr><td><picture><img alt="&nbsp;HOWEVER!" src="../../../_rsc/_img/signs/wording/However/vert/deep-red_15x75px.png" /></picture></td><td>
    
<h4 align="center">If you need <mark>markdown</mark> beyond moderately formatted text,<br />here is my ounce of teaching illustrated by this repository.</h4>

</td></tr></table>

<p dir="rtl"><b>.Markdown forgives</b>»<br /><b>«GitHub doesn't</b><br />(for <a href="https://www.merriam-webster.com/dictionary/TL%3BDR">TL;DR</a>)</p>

<table><tr valign="top"><td>
    
## Editors and Tools

Simple Markdown is readable without <span title="&nbsp; What You See Is What You Get"><ins>WYSIWYG</ins></span>, and no editor will support it. 
No IDE (such as Visual Studio) guarantees a "native" browser experience. Thus, the editor of choice is www.github.com, toggling _Edit_ and _Preview_.

* There's no excuse to avoid grammar-checking browser plugins.
* View releases on browsers with different engines.
* Always preview the mobile presentation to ensure it is passable and navigable (but don't expect a pretty layout on small screens).

## Limitations

### Markdown

- Markdown doesn't supply codes/symbols akin to HTML or rich-text formats (to begin with essential non-breaking elements).
- Native markdown tables are intended for small portions.
- There are no variables in markup (Remember, it's plain text).

### Git

<b>The saddest experience:</b> you can't include shared content and snippets but <kbd>COPY-PASTE</kbd>. (While even elementary repositories have common headers and footers of READMEs.) Next:

- GitHub <s>mercilessly</s>&thinsp;predictibly wipes out _styles_, _classes_, and most other formatting.\
(Thus, you can't remove borders in both "marked down" and HTML-made tables.)
- There's no overlay for image loading, but blank space &ndash; readers may be unaware of this and skip your beautiful illustrations.
- Many (if not most) Q&A tricks for markdown won't work on Git.
- It's easier to list what the GitHub site editor has (a few shortcut keys) rather than what's wanted: toolbars, context menus, auto-saving, and so on.
- GitHub is neither the swiftest nor the smartest markdown engine. Love it or leave it.

## More than text

### Diagrams

+ Good news: GitHub renders `mermaid` diagrams in markdown.\
(If you don't know them, a <a href="https://mermaid.js.org/intro/">quick tour</a><sup>🧜🏼‍♀️</sup> is worth a look).
+ Entity names can be made into HTML links (but not in every type&thinsp;**!**).
+ "Mermaids" mushrooming gives hope to see WYSIWYG tooling soon.

"Mermaids" are beautiful, but not for drawings. For a specific layout or artistic look, you need to save a drawing in another app.

### Pictures

+ There's nothing wrong with including images in documents, but their size is. Also, markdown on Git won't support goodies like linkable picture areas, images in pop-ups, or big icons.

### Pictograms / Symbols

GitHub markdown renders pictograms from <code>:<i>emoji</i>:</code> codes, but it's the same collection as in _emoji keyboard_ (<kbd>Win+.</kbd> for Windows users). Raw graphic symbols are better than their code names unless a document must be saved as <samp>ASCII</samp>.

To my knowledge, the only exception (inserted by code only) is a dozen of Git's custom emojis, of which I'd only consider <code>:octocat:</code>, <code>:atom:</code> and <code>:electron:</code>.

Review [HTML symbols](https://www.w3schools.com/charsets/ref_html_symbols.asp)<sup>🔗</sup> as a great enhancement of selections.

> [!WARNING]
> Browsers may show some pictograms differently. Find out the differences in this snapshot:
> 
> <a href="https://github.com/BYTESHAUS/read-write/blob/main/README%2B/pencraft/README%2B/essays/README+/AI-2020s.md#evidence"><img alt="&nbsp;string of emojis presented different" src="../../../_rsc/_img/snap/screen/emojis_diff-browsers.jpg" title="&nbsp;Click to see how it looks in yours" /></a>

🔵 For regular authoring, consider a library of authentic pictograms (to include with `<picture>` / `<img>`).

### Miscellany

Keep in mind inherently supported `code snippets` with `diffs`, [math expressions](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions)<sup>:octocat:</sup>, admonitions, and [badges](https://github.com/badges/awesome-badges)<sup>🔗</sup>.

## HTML

HTML elements must be in play even for the purest text: markdown has neither a non-breaking space nor a hyphen. The richer the content, the more HTML you will use.

Surprisingly, the inevitable `<table>` can keep pure or mixed markdown in cells &thinsp;&ndash;&thinsp; put an empty line before and after.

## Tips and advice

Advice **No.1** is "don't try to hack Git-markdown." Even if you manage to style some elements one day, Git may sweep this out tomorrow.

Besides symbols, the best HTML pals of markdown writers are

+ `<details>` expandables to mitigate the volume hit and for optional parts.
+ `<table>` - needs explanation?
+ `<sub>`, `<sup>`, and `..[v]align=..`.

### Footnotes: Built-in and fancy

+ Numbered footnotes are academic and convenient, and you can use [the <samp>:octocat:</samp>supported](https://github.blog/changelog/2021-09-30-footnotes-now-supported-in-markdown-fields/) with little maintenance overhead[^🙋].

[^🙋]: You aren't tied to numbers, since autonumbering sorts anything in square brackets by order of appearance.

+ But a digit itself won't tell much about its subject (and you may not want to jump forth and back between clauses). Mnemonic superscript references are eye-catching<sup>🙋</sup>.\
&nbsp; &nbsp; <sup>🙋</sup> <samp>You can invent your footnotes vocabulary, as I use _raising hand_ to voice presonal opinion.</samp>

### Links suffixes

Named links are practiced overall, but they can distract. You may hint that a URL goes **outside**: [Docs as code](https://www.writethedocs.org/guide/docs-as-code/)<sup>🔗</sup>. 
Next, narrow mnemonics to hint at frequently referred resources, like:\
[Reactive programs](https://en.wikipedia.org/wiki/Reactive_programming)<sup><b>w</b></sup>,&nbsp;&nbsp;
[Trending C#](https://github.com/trending/c%23)<sup>:octocat:</sup>,&nbsp;&nbsp;
[charts samples](https://mermaid.js.org/syntax/examples.html)<sup>🧜‍♀️</sup>,&nbsp;&nbsp;
[co- _vs._ contravariance](https://learn.microsoft.com/en-us/dotnet/standard/generics/covariance-and-contravariance)<sup>🪟</sup>,&nbsp;&nbsp;
[`C# Lookup`](https://learn.microsoft.com/en-us/dotnet/api/system.linq.lookup-2)<sup>🪟</sup>,&nbsp;&nbsp;
[.NET conf 2024](https://www.youtube.com/watch?v=ikSNL-lxolc)<sup><picture><img src="../../../_rsc/_img/logo/logo-youtube_h12px.jpg" title="&nbsp;link to YouTube video" /></picture></sup>.

### <a id="link-achors" />Link🔗 anchors ⚓

Prefer `<a id="anchor_name" />` for sustained (internal) links to avoid changeable and motley `#-heading`.

```diff
-   ## Unlinkable fancy header,,🐈‍⬛!!..
+   ## <a id="feline_anchor" />unlinkable fancy header,,🐈‍⬛!!..

// somewhere ...
... <a href="../animal_stories.md#feline_anchor">fancy cats</a> ...
```

### Images

Don't leave clickable images unless they are links or a detailed (bigger) version &thinsp;&ndash;&thinsp; HTML `<picture>` to rescue.

### Last but not least &thinsp;&ndash;&thinsp; hiding things

💡 You may like to **preserve** some content (e.g., draft or preliminary).\
⚓ The rich format proposed here will need **anchors** for editing navigation.\
💬 **Comments**.

+ You can use a `markdown` footnote trick:
```markdown
[Any content you want to hide]: #
```
+ But the `HTML` comment is trimmer:
```HTML
<--          THIS ANCHOR WILL CATCH YOUR VIEW                   -->
```

</td><td><picture><img width="150px" alt="&nbsp;LONG READ" src="../../../_rsc/_img/signs/LongRead/bar/vert/3400x50px.jpg" /></picture>
</td></tr></table>
<!--                                                         W R A P - U P                       --!>
<table><tr valign="center"><td><picture><img width="200px" alt="&nbsp;WRAP UP" src="../../../_rsc/_img/signs/WrapUp/counter-rotate/80x144_fold.jpg" /></picture></td><td>

### 🎉You made it to a markdown lord and now&nbsp;...

You may consider Git-supported dialects as [flavored markdown](https://github.github.com/gfm/)<sup>:octocat:</sup> and converters as [PanDoc](https://pandoc.org)<sup>🔗</sup>.\
And/or GitHub Pages (GitHub.io) that you can add to a Git profile.

There are loads of content management and site creation tools for big projects that are more suitable and professional than markdown-on-Git. 
There are also richer environments for collaboration on tech/sci documents, like [Jupyter Notebook](https://jupyter.org)<sup>🔗</sup>.

</td></tr></table>

## Appendix. "Dirty tricks"

Besides obvious gimmicks, some others require disclosure.

<details><summary><ins>&nbsp; &nbsp; &nbsp;<b>F<samp>&thinsp;O&thinsp;R&thinsp;M&thinsp;A&thinsp;T&thinsp;T&thinsp;I&thinsp;N&thinsp;G</samp></b>&nbsp; &nbsp; &nbsp;</ins></summary>

<table align="center"><tr></tr><tr><td>Centered or right-aligned block quote</td></tr></table>

\___________</details>

<details><summary><ins>&nbsp; &nbsp; &nbsp;<b>T<samp>&thinsp;A&thinsp;B&thinsp;L&thinsp;E&thinsp;S&thinsp;</samp></b>&nbsp; &nbsp; &nbsp;</ins></summary>
&nbsp;

+ Markdown automatically highlights alternative rows, but by inserting `</tr><tr>` you can master it.

\___________</details>

🐝 ... _to be continued_ ... 🐝

<div align="center">___________<br />🔚... 🌙 2025-2027.. <samp><b>Β</b>yteshausmeister</samp> </div>
