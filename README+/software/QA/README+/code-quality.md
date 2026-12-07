<table><tr></tr><tr valign="center"><td width=30%>
  <picture><img src="../../../_rsc/_img/photo/build/pour_concrete.jpg" alt="&nbsp; Pouring concrete" title="&nbsp;Image credit: jkcement.com&#013;&#010;(for illustration purposes only)" /></picture>
</td><td>

### Continuing the [building metaphor](../../../pencraft/README+/essays/README+/SW_architect-aTake.md), _`code`_ (from assembler to high-level statements) is the <mark>cement</mark> of software. Its quality is hard for spectators to notice and isn't critical for booths.

### Nevertheless, it ought to be of a superior grade for sky-scraping, heavy-duty, or complex constructions.

> ### As in buildings, poor code quality leads to menacing cracks, which no design clamps would hold for long.

</td></tr></table>

MERMAID MERMAID <ER<AID

<div dir="rtl">,<b>Junior</b> developers write poor code<br/>
,those who <b>advance</b> &ndash; good code<br/>
,<b>experts</b> avoid to write code<br/>
<ins>,<b>gurus</b> only delete code&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</ins></div>
<p dir="rtl">(.and the &nbsp;<b><i><samp>A&thinsp;N&thinsp;O&thinsp;N&thinsp;Y&thinsp;M&thinsp;O&thinsp;U&thinsp;S</samp></i></b>&nbsp; nailed it)</p>

<h1 align="center"><sub><code>Code&nbsp;</code><mark><code>quality</code></mark></sub><br />&#8659;<br />HIGH Q<samp>UALITY</samp> C<samp>ODE</samp></h3>

### &nbsp; 👓reviewed&thinsp;_&_&thinsp;tested🧪,<br />&nbsp; &nbsp;  &nbsp; <sub>🪳</sub>bug-unfriendly<sub>⛔</sub>, <br /> &nbsp; &nbsp; &nbsp; &nbsp; 🐘rests on well-tempered [**partitioning and names**](../../design/code-layout/README.md), <br /> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; 🥼follows acknowledged guidelines (ꜱᴏʟɪᴅ, ᴅʀʏ, ᴋɪꜱꜱ, ...), <br />&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp;  &nbsp; and also: 

+ [x] **reads** in both directions<sup>↔️</sup>,
+ [x] accumulates and **teaches** techniques and gimmicks,
+ [x] **inspires** to contribute (rather than to re-write/refactor).

<div align="right"><sup>↔️</sup> <samp>An onboarding developer can learn the domain from code, while a domain expert will grasp the implemented application logic.
<br />(Sure, both assisted and with documentation.)</samp></div>

## Isn't it just `clean code`?

Tentatively, yes. For example, bug-adverse boilerplate suggested here decreases clarity.

###  Doesn't quality clean code?

CAN BEAUTIFY, CAN SPOIL

## <samp>Re:</samp> Bugs 🪳

Bug-**free** code can nevertheless be bug-**prone**. Coding style must be bug-**unfriendly** to minimize the risk of introducing an error by change (regardless of whether tests will promptly detect one or not).

**High-quality code shall present**

+ syntax that prevents typos<sup>🎼</sup> and mistakes<sup>🥎</sup>,
+ pronounced logical flows (e.g., early returns, shallow enclosures),
+ foolproof input/import.

The highest merit is that even a breaking change won't surprise authors and users with unexpected side effects.

Code optimization (deleting redundancies, merging common logic and data, shortening syntax) that retains readability<sup>📖</sup> is prize-winning :\
**less code** yields **less soil for bugs**.

\___________

&nbsp; &nbsp; &nbsp; <sup>🎼</sup> <sub>e.g. `space.Single` instead of `" "` and other [C# tricks](../../../.net/README+/cs-hints.md)</sub>\
&nbsp; &nbsp; &nbsp; <sup>🥎</sup> <sub>Plenty of magic strings and numbers, deceptive names, accidental casts, or "ghost" arguments (to name a few).</sub>\
&nbsp; &nbsp; &nbsp; <sup>📖</sup> <sub>Languages provide more and more sugar to make one-liners of methods, but you must stop when this obfuscates lucidity (e.g., you must "unpack" to debug).</sub>

## <samp>Re:</samp> Quality assurance 🧪

> [!NOTE]
> Test coverage may (and shall) share realization with or even originate from [Test Driven Development](../../tests/), but is **primarily** intended to examine software mechanically 
(no matter whether implemented before the subject or _post factum_).
> 

Ample, even overlapping tests may be efficient to patch buggy and badly joined applications, while quality code doesn't need the whole cover of prescribed/automated scrutiny: unit, integration, and performance.

Enough quality code allows one to focus on tests where _errare humanum est_:

* bottlenecks: intricate logic, performance, accuracy,
* subjects of frequent changes,
* dependencies on imports and external parts.

... and give more air to avoid [tests pitfalls](../../tests/asQA/README+/QA_tests-pitfalls.md).

## Conclusion

**A)** The traits listed above are <samp><b><ins>NOT</ins></b></samp> acceptance criteria, **but** utmost aims. 
Even if a team comes close to them, the code won't be a book of design revelation &thinsp;&mdash;&thinsp; it still owes quality [documentation](../../docu) or/and tutoring.

**B)** While design hammers formworks of code <mark>concrete</mark>, [coding frames](https://github.com/byteshaus/use-dev/tree/main/README%2B/frames) reinforce it.

**C)** Coding isn't a self-contained activity but an ingredient of software, along with design, tests, and documentation. Where quality is a motive, derivative, and bonus.

Quality code does the work of <ins>introducing</ins> design rather than prompting deciphering and patching.

## Moralité

### With all that said, **why does flawed code prevail and _clean code_ migrate to buzzwords?**

1️⃣ Deficient code is written and deployed much faster, cheaper, and without heated debates.<sup>🥴</sup> And as it does the job, especially on short sprints, counter-arguments fade.

2️⃣ Benefits of quality code lag for all beneficiaries<sup>👨‍👩‍👧‍👦</sup>, as exponentially growing issues from bad software parts.\
The point at which trivial changes cost extremely much, security breaches manifest themselves, or controllable chaos goes out of control may be crucial, but is often postponed to future releases<sup>🪂</sup> or sometimes product lifecycles<sup>🏠</sup>.

3️⃣ Intentions for quality are commendable, but if efforts aren't unanimous and **complete**, the resulting code will be the same deficient, but incur a massive overhead. 

Top up with the fact that not every developer self-reflects on "_submit and forget_" practice, and not every project lead/manager will draw a golden section between profanity and academism. 

\___________\
&nbsp; &nbsp; &nbsp; <sup>🥴</sup> <samp>Provided one doesn't bother with good developer principles.</samp>\
&nbsp; &nbsp; &nbsp; <sup>👨‍👩‍👦‍👦</sup> <samp>Customers, developers, testers, users, and project organizers.</samp>\
&nbsp; &nbsp; &nbsp; <sup>🪂</sup> <samp>When its originators may be safely on other projects, leaving time bombs and minefields to others.</samp>\
&nbsp; &nbsp; &nbsp; <sup>🏠</sup> <samp>As conservative systems with established market share: ERP, bookkeeping.</samp>

<table><tr></tr><tr valign="top"><td>

## Afterword. Still mediocre code &nbsp;&mdash;&nbsp; Why<samp>⁉️</samp>

Apart from environments where seeds of good code won't bloom<sup>:wilted_flower:</sup> or shall not be planted<sup>:desert:</sup>, 

### motivated smart teams may not achieve high quality even in favorable conditions with sufficient resources and granted freedoms.

Besides "classical" over-creativity and procrastination, the trivial reasons could be:

- gross formality at the expense of design and communication,
- "egocentrism": low feedback (code review, pair programming, coaching) and reluctance to learn (especially from critique),
- canceled or postponed iterations&thinsp;/&thinsp;refactoring&thinsp;/&thinsp;cleaning,
- hesitation in using and contributing to shared code (from team/enterprise foundations up to open source)

But the highest barrier lies in what can be described in this key IT quote:

> [«**Simplicity does not precede complexity but follows it.**»](../../../pencraft/README+/quotes/README+/cornerstones.md#complex2simple) ...

Many can build complex abstractions around tasks. Fewer have a vision for the next step &thinsp;&mdash;&thinsp; simplify.

___________\
<sup>🥀</sup> <samp>Budget/time jaws, code conveyors, unsuited teams, bad management, or intentional obfuscation.</samp>\
<sup>🏜️</sup> <samp>Prototypes, stand-alone auxiliaries, temporary solutions.</samp>

</td><td width="30%">
  <a href="../../../_rsc/_img/photo/blog/mount/DevVsMonolyth.jpg"><img alt="&nbsp; Stone monolyth" src="../../../_rsc/_img/photo/nat/DerAlteSchwede.jpg" title="Waterfall monolyth again..." /></a>
</td></tr></table>

Also, prominent individuals may develop great parts/apps alone and are so keen on keeping all details and the whole picture in mind that they don't need to, and like to lose time with code organization. 

However, these cases are exceptional, not about enterprise development, and mostly in the past.


BENTO MENU

If it works, why does it matter?

## CHAPTER. TRAITS of BAD DECISIONS

Variable litter (still in scope but not required there).

<sub>[![Arc Deco.](../../../_rsc/_img/ArcDeco/ArcDeco-bar-14px_rounded.png)](../../../software/ArcDeco/README.md)</sub>&thinsp;

___________\
<picture><img src="https://img.shields.io/badge/code-quality-brightgreen?logo=pinboard" /></picture>
<div align="right"><samp>...🌜2023-2026.. <b>B</b>yteshausMeister</samp> 🔚</div>
