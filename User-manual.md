<img src="https://user-images.githubusercontent.com/82351204/181130949-153384e7-4ea4-4c3b-a9c4-604e91c48887.gif" width="300" align="right" />


# Getting Started
All user preferences are managed through Desmos Unlocked's popup UI. To access this popup in you browser, click on the Desmos Unlocked icon located to the right of the URL bar. In Firefox, the icon should appear automatically. In Chromium browsers, you may need to pin the extension first.

Changes to preferences made in the popup window are reflected automatically in the graphing calculator. You do not need to refresh the page after changes a preference. You can also update these preferences anywhere; you don't have to navigate to the Desmos graphing calculator before making changes. The one exception is the "Enable extended shortcuts" setting, which requires a reload after toggling for the change to take effect in the calculator. If you forget this step, then you may notice that Desmos fails to render the symbol for a shortcut you've typed.


# Symbols Shortcuts

Desmos Unlocked allows you to use many more mathematical shortcuts for symbols in the graphing calculator than the Desmos defaults. You may already be familiar with shortcuts like `pi`, `phi`, and `int`, which produce `π`, `φ`, and `∫`, respectively by default in the graphing calculator. Desmos treats `π` as a constant, `φ` as a variable, and `∫` as the start of an integral expression. In a similar way, Desmos Unlocked to type things like `gamma` and `to`, and have them substituted into `γ` and `→`. `γ` is treated as a variable, and `→` is recognized as a special symbol used with tickers. Most of the shortcuts provided by this extension produce symbols that are treated as variables, though some are treated as parts of special expressions.

Shortcut substitution is done through the [MathQuill](https://github.com/desmosinc/mathquill) formula editor, which replaces supported LaTeX  commands (excluding the leading backslash) with nicely rendered symbols.
## Desmos defaults

These are the shortcuts enabled by default in the graphing calculator without any extensions.

## Basic symbols

The basic symbols are mostly Greek letters, with some other common symbols thrown in. Most are treated as variables, including `pm` (`±`), `mp` (`∓`), `perp` (`⊥`), and `parallel` (`∥`).

## Advanced shortcuts

Almost all the advanced shortcuts become treated as variables, including `dot`, `vec`, and `hat`. Even the fonts (like `mathsf`) are treated this way, which may be unexpected.

## Extended shortcuts

If the extended shortcuts feature is enabled, the MathQuill formula editor is overridden whenever the calculator first loads. These preload modifications to MathQuill add hundreds of new shortcuts available for use in the graphing calculator. Many shortcuts are aliases for the same symbol. For example, `notin`, `cong`, `equiv`, `oplus`, and `otimes` all map to the symbol `≡`. Since many shortcuts collide with other shortcuts and function names (e.g. `isin` and `sin`, `psi` and `epsilon`, etc.), you may consider using a different alias for a symbol if another is giving you trouble.

# Other options

## Breakout characters

## Auto-parenthesize functions

## Enable shortcuts in subscripts
