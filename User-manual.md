<img src="https://user-images.githubusercontent.com/82351204/181130949-153384e7-4ea4-4c3b-a9c4-604e91c48887.gif" width="300" align="right" />


# Getting Started
All user preferences are managed through Desmos Unlocked's popup UI. To access this popup in you browser, click on the Desmos Unlocked icon located to the right of the URL bar. In Firefox, the icon should appear automatically. In Chromium browsers, you may need to pin the extension first.

Changes to preferences made in the popup window are reflected automatically in the graphing calculator. You do not need to refresh the page after changes a preference. You can also update these preferences anywhere; you don't have to navigate to the Desmos graphing calculator before making changes. The one exception is the "Enable extended shortcuts" setting, which requires a reload after toggling for the change to take effect in the calculator. If you forget this step, then you may notice that Desmos fails to render the symbol for a shortcut you've typed.

# Symbols Shortcuts

Desmos Unlocked allows you to use many more mathematical shortcuts for symbols in the graphing calculator than the Desmos defaults. You may already be familiar with shortcuts like `pi`, `phi`, and `int`, which produce `π`, `φ`, and `∫`, respectively by default in the graphing calculator. Desmos treats `π` as a constant, `φ` as a variable, and `∫` as the start of an integral expression. In a similar way, Desmos Unlocked to type things like `gamma` and `to`, and have them substituted into `γ` and `→`. `γ` is treated as a variable, and `→` is recognized as a special symbol used with tickers. Most of the shortcuts provided by this extension produce symbols that are treated as variables, though some are treated as parts of special expressions.

Shortcut substitution is done through the [MathQuill](https://github.com/desmosinc/mathquill) formula editor, which replaces supported LaTeX  commands (excluding the leading backslash) with nicely rendered symbols.

<p align="center">
    <img src="https://user-images.githubusercontent.com/82351204/181140961-ea0c3008-8710-40ba-ba36-6fce2094a1db.gif" />
</p>

## Desmos defaults

These are the shortcuts enabled by default in the graphing calculator without any extensions.

## Basic symbols

The basic symbols are mostly Greek letters, with some other common symbols thrown in. Most are treated as variables, including `pm` (`±`), `mp` (`∓`), `perp` (`⊥`), and `parallel` (`∥`).

## Advanced shortcuts

Almost all the advanced shortcuts become treated as variables, including `dot`, `vec`, and `hat`. Even the fonts (like `mathsf`) are treated this way, which may be unexpected.

## Extended shortcuts

If the extended shortcuts feature is enabled, the MathQuill formula editor is overridden whenever the calculator first loads. These preload modifications to MathQuill add hundreds of new shortcuts available for use in the graphing calculator. Many shortcuts are aliases for the same symbol. For example, `notin`, `cong`, `equiv`, `oplus`, and `otimes` all map to the symbol `≡`. Since many shortcuts collide with other shortcuts and function names (e.g. `isin` and `sin`, `psi` and `epsilon`, etc.), you may consider using a different alias for a symbol if another is giving you trouble.

<details><summary>List of extended shortcuts</summary>

```
triangleright larr amalg downarrow uplus not Leftarrow preceq emsp del 
superset harr lrarr lbrack ni swarrow simeq nsubeq ring integers textup 
complex ngtr nsupeq bullet cdots Reals notsup bigoplus notin ComplexPlane 
Quaternions nsube niton impliedby supeq sqsubseteq bigcup parallelogram 
lbrace cuz doesnotcontain bigodot Re notsupe gets Probability in 
Rightarrow Leftrightarrow Projective nsubseteq hookrightarrow ellip dArr 
notsub textsc partial bigvee nsub nsupseteq otimes exist dots subseteq 
ll updownarrow rceil imag leftharpoondown oplus Longleftarrow biguplus 
mathbb spadesuit bigtriangleup lArr cup propto frown ddots nwarrow 
varnothing quaternions textnormal exists sube isin sqsubset supsete prec 
lrArr Uparrow notsubset or smallsetminus diverges alephsym notcontains 
nsubsete dnArr longrightarrow textbf clubsuit real bigsqcup Hamiltonian 
Complexes converges sf circledot union probability star supe rArr 
intersect lowercase Updownarrow Real land supersete qquad mapsto notsube 
imaginary prop leftrightarrow because succeq image smile text sharp wr 
nsuperseteq nexist italic rightarrow texttt Longleftrightarrow Imaginary 
primes circ top angstrom flat cap superseteq xists alefsym tt oslash 
Naturals dagger nsupersete reals italics nearrow rbrace searrow nsubset 
nabla dnarrow notsupersete bowtie asymp bigcirc Angstrom nsupset oint 
subsete notsuperset textrm Im leftharpoonup hellip Rationals odot nsup 
projective neg Primes therefore longleftrightarrow em bigwedge 
longleftarrow closecurlybrace vert wp doteq dnArrow lowast emptyset 
textit pounds models Integers loast bigtriangledown textsf cong 
Complexplane subset strong dashv sqcup notsupsete notsubeq heartsuit 
opencurlybrace hArr nless wedge setminus notsubsete ellipsis rationals 
rfloor complexes and notsupeq Complex uparrow xist contains AA 
intersection degree notni nsuperset uppercase bot nsupe notsuperseteq 
Oslash measuredangle perpendicular nothing rarr textmd part therefor 
dnarr uarr diamondsuit rightharpoonup rbrack empty circle ldots 
notsubseteq ominus supset nsupsete supseteq nexists Longrightarrow 
equiv natural textsl imagin implies lceil ell bigotimes complexplane 
lor darr slash quad Downarrow sqcap alef hellipsis subeq triangle hbar 
surd vdash notsupseteq aleph lfloor bull gg ang hookleftarrow angle 
leftarrow emph vee ddagger iff diamond sqsupset ast naturals sqsupseteq 
rightharpoondown bigcap bold uArr notsupset succ vdots sub triangleleft
```

</details>

Many of these shortcuts may have unexpected behavior, more so even than the advanced shortcuts. Experiment with them to see their behavior in the graphing calculator.

⚠️ Expressions in graphs made using extended shortcuts will not render for people without Desmos Unlocked installed. The graphs will still run normally for them, but they will see empty expressions in the expressions window. This only applies to extended shortcuts. Consider avoiding extended shortcuts if you intend to share your graph with people who might want to view edit the expressions but are not using the extension (or who do have the extension but have the extended shortcuts feature disabled).

# Other options

## Breakout characters

Breakout characters are characters which will take the cursor out of a superscript. By default, Desmos registers `+`, `-`, `=`, `<`, `>`, and `*` as breakout characters. This can lead to the potentially frustrating behavior of typing e <sup>x</sup> + 1 when you intended to write e <sup>x + 1</sup>. You can modify the breakout characters by editing the textbox. 

⚠️ Be careful, if you include spaces in the textbox, the space character will be registered as a breakout character.

## Auto-parenthesize functions

When enabled, this options makes Desmos auto-parenthesize all functions, like `ln`, `sin`, `tan`, etc.

## Enable shortcuts in subscripts

Shortcut substitution in subscripts is disabled by default. This option allows you to make MathQuill accept shortcuts while the cursor is in a subscript.
