<h1 align="right">Design &nbsp;&larr;&nbsp; M<samp>ODEl</samp> &thinsp;&rarr;&thinsp; &Sscr;<samp>AMPLES</samp> <sup>♟️</sup><samp>🧮</samp><sup>🎨</sup><sub>🧱</sub></h1>

> ### The planning and presentation of general-purpose software features require both a pictorial and [driving](../drive/README.md) playground for [modelling](../parts/README+/app-model.md).
>
> ### The following samples are here to serve us with inspiration and prototypes:

## &nbsp;
# <a id="chess"/>[]()♟️&thinsp;&Cscr;<samp>&thinsp;H&thinsp;E&thinsp;S&thinsp;S</samp> &nbsp;&ndash;&nbsp; [<ins>M<samp>ath</samp></ins>](#math) &nbsp;&ndash;&nbsp; [<ins>I<samp>mages</ins></samp>](#images) &nbsp;&ndash;&nbsp; [<ins>S<samp>tills</samp></ins>](#stills)

<p dir=rtl><b>.Chess speaks for itself</b><br /><i>Hans Moke Niemann, GM, 2022</i></p>

This popular board strategy of all time, with fast-to-learn rules, renders a favorable playground for software logic. Other traits are...

### Reversibility: full and plain

The conventional record of moves allows one to track a finished or in-progress game back to any point. The _reverse_ is just a specular move (with the recovery of taken figures).

### Value-action substitution

A game "macro" can be either moves (*actions* that change the board) or alternating board layouts (*value*, which moves result). 
The layout can be reproduced from moves and vice versa; thus mixed notation can also serve (though extraordinarily).

### Multiuser

Chess assumes two (i.e. a multiplayer application), who make moves in turn or decide to end the game, but there's a judge and timer, who follow the game and may change its progress.
Thus, any action (start, move, resign, undo) requires the approval or notification of others.

### Multi-value note of the _move_

Various actors set async props of a move/action:

+ player, arbiter &rarr; move/action notation
+ clock &rarr; timestamp
+ player &rarr; comment* (optional)
+ engine/expert &rarr; assessment* (optional)

### Duration, size, and space

Playing chess is predictably finite<sup>:1234:</sup>, while any initiative may unleash the figures, _8x8_ layout, or time control and result in perpetual movement.\
&nbsp; &nbsp; <sup>🔢</sup>&nbsp;<sub>Theory and rules limit moves to 5`949 with prevailing numbers on practice far below fivescore.</sub>

Concise notation of moves and layout could allow IBM&nbsp;305 RAMAC in 1957 to maintain and output an archive of all known tournaments.

## &nbsp;
# <a id="math"/>[<ins>C<samp>hess</ins></samp>](#chess) &nbsp;&ndash;&nbsp; 🧮&thinsp;M<samp>&thinsp;A&thinsp;T&thinsp;H</samp> &nbsp;&ndash;&nbsp; [<ins>I<samp>mages</samp></ins>](#images) &nbsp;&ndash;&nbsp; [<ins>S<samp>tills</samp></ins>](#stills)

<p dir=rtl>«<b>&thinsp;A&thinsp;l&thinsp;l &nbsp; i&thinsp;s &nbsp; N&thinsp;u&thinsp;m&thinsp;b&thinsp;e&thinsp;r</b>&thinsp;»<br ><span title="Pythagoras, 570-495 BC"><i><ins>Πυθαγόρας</ins></i></span></p>

The study of logic and **math** with its formalism has predetermined programming. As hardware could run decent algebra instructions, low- and high-level languages on it could render fundamental mathematical functions for programmers.

More specific functions can be found in external libraries, and if not, are the subject of tailored development: from a casual task for non-mathematicians to scientific theses (as some _ computer-assisted proofs_). 

* Arguments and results of functions are not only numbers but also compound and highly abstract structures. 
* A simple or not formula may spare loads of modification storage and still be swift. 
* Contrariwise long or resource-consuming calculations can serve as _proof-of-work_, performance tests, and simulation of load.

### Reversibility

Codes may rely on mathematical *invertibility* (to undo and browse changes) while [one-way functions](https://en.wikipedia.org/wiki/One-way_function)<sup><b>w</b></sup> may suit trace or hack safety.

Value differences may suggest a mathematical operation to reproduce, or disclose a function (_e.g._, one point for an exponent, and two for a line).

### Optimization

Parallelization (multi-threading) of algorithms, when applicable, tangibly speeds up calculations even on mediocre two-core machines.

## &nbsp;
# <a id="images"/>[<ins>C<samp>hess</samp></ins>](#chess) &nbsp;&ndash;&nbsp; [<ins>M<samp>ath</samp></ins>](#math) &nbsp;&ndash;&nbsp; 🎨&thinsp;&Iscr;<samp>&thinsp;M&thinsp;A&thinsp;G&thinsp;E&thinsp;S</samp> &nbsp;&ndash;&nbsp; [<ins>S<samp>tills</samp></ins>](#stills)

<p dir=rtl><b>,When I am in a painting<br>.I'm not aware of what I'm doing</b><br><i>Jackson Pollock (1912-1956) </i></p>

The editor of **raster images** is the richest and most multifaceted support for thinking in application design: presentation, processing, and persistence. 
All three of these ask for optimization (equally logical and tricky).

Maps of pixels range from grayscale thumbnails to giant high-density multi-layered canvases or animations. 

### Changes

Changes on canvas differ from unique artistic strokes to strict procedures and may apply to the whole image, its masked parts, selected colors, or layers. 
Actions vary from simple (flip, rotate) to highly processed retouching or effects.

## &nbsp;
# <a id="stills"/>[<ins>C<samp>hess</samp></ins>](#chess) &nbsp;&ndash;&nbsp; [<ins>M<samp>ath</samp></ins>](#math) &nbsp;&ndash;&nbsp; [<ins>I<samp>mages</samp></ins>](#images) &nbsp;&ndash;&nbsp; 🧱&thinsp;&Sscr;<samp>&thinsp;T&thinsp;I&thinsp;L&thinsp;L&thinsp;S</samp>

<p dir=rtl><b>In some mysterious way woods have<br />
.never seemed to me to be <mark><b>static</b></mark> things<br /></b>
;In physical terms, I move through them<br />
,yet in metaphysical ones<br />
.they seem to move through me<br />
___________<br />
<i>John Fowles</i> (1926-2005), <i>(post)modernist</i></p>

**First and foremost**, software design asks for <ins>"static" plain bare figures</ins>, which make core models. The preceding samples are more in motion ("dynamic") &thinsp;&mdash;&thinsp; they have properties and hierarchies but are more demonstrative of processes that change them.

"Static" models can be altered and async too, but they must demonstratively represent hierarchies, parametrization, and initialization. 

Writing/books may be a perfect case, and the neighbor repo use-dev➡️ explores how to make them [more flexible](https://github.com/byteshaus/use-dev/blob/main/README+/techniques/README+/polymorphism+/README+/prop_shift.md) and implements them in [AbcModels](https://github.com/byteshaus/use-dev/tree/main/src/TuttiFrutti/AbcModels).

<table><tr><td><picture><img width="75px" alt="&nbsp; WRAP UP" src="../../../_rsc/_img/signs/WrapUp/counter-rotate/50x200.jpg" /></picture></td><td>

Developers can select a sample or model that fits the features under development and implement (or reuse) prototypes with tests. 

> ### However, put them all together on the mental greenfield of a growing application to plan:

+ parallelism and asynchrony,
+ undo-redo,
+ conversions, as of [physical units](https://github.com/BYTESHAUS/use-dev/blob/main/README+/parts/MultifacetVal/README.md) or multi-cultural UI.

and mix them (_e.g._, async undo-redo,  or multicultural as units).

</td></tr></table>

___________\
🔚 🌕 <samp>2023-2027.. **B**yteshausmeister</samp>
