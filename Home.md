# FastComponent
-
-
-
# TweeningSystem

<details>
    <summary><strong>Table of contents</strong>(click to expand)</summary>

- [ITweeningComponent](#itweeningcomponent)
- [TweeningComponent](#tweeningcomponent)
- [Others](#others)

</details>

## ITweeningComponent

An interface for the TweeningComponent. Any other [Component](https://docs.cocos.com/creator/2.4/api/en/classes/Component.html?h=component) of the TweeningSystem should implement this. 
Two variables are declared in this interface:

### TSInformator

A non-component class that stores information about the TweeningSystem's [Component](https://docs.cocos.com/creator/2.4/api/en/classes/Component.html?h=component).

- **Extends** [BaseMasterClass](#basemasterclass)

- **Variables:**
    - details {[string](#string), [property](#cc.property)}: The [Component](https://docs.cocos.com/creator/2.4/api/en/classes/Component.html?h=component)'s name, making it easier to locate in the panel or distinguish from others.
    - main {[CCNode](#cc.node), [property](#cc.property)}: The main target of the tween which will be generate in runtime of this Component.
    - silent_backend {[boolean](#boolean), [property](#cc.property)}: Through a message after passing the Condition and executing Mechanics.
    - condition_type {[ConditionType](#conditiontype), [property](#cc.property)}: How this [Component](https://docs.cocos.com/creator/2.4/api/en/classes/Component.html?h=component) handle the Condition.
    - reset_type {[ResetType](#resettype), [property](#cc.property)}: How this [Component](https://docs.cocos.com/creator/2.4/api/en/classes/Component.html?h=component) reset the Condition.
    - mechanic_execution_mode {[ExecutionMode](#executionmode), [property](#cc.property)}: How this [Component](https://docs.cocos.com/creator/2.4/api/en/classes/Component.html?h=component) execute the Mechanic.

- **Methods:**
    - tween() {[cc.Tween](#cc.tween)<[any](#any)>}: Return the [tween](#cc.tween) instance of the which main target is `main`.

### TSEditorManager

A non-component class manages and stores data for Conditions and Mechanics after editing on the panel.

## Others

### Cocos Types

#### [cc.Node](https://docs.cocos.com/creator/2.4/api/en/classes/Node.html?h=node)
#### [cc.Tween](https://docs.cocos.com/creator/2.4/api/en/classes/Tween.html?h=tween)

---

### Basic Types
These are simplest units of data.
If you don't know anything of this. Better [Learn by yourself](https://www.typescriptlang.org/docs/)

#### boolean
The most basic datatype is the simple true/false value, which JavaScript and TypeScript call a `boolean` value.

<pre class="shiki light-plus twoslash lsp" style="background-color: #FFFFFF; color: #000000"></div><div class='code-container'><code><div class='line'><span style="color: #0000FF">let</span><span style="color: #000000"> </span><span style="color: #001080"><data-lsp lsp='let is_done: boolean' >is_done</data-lsp></span><span style="color: #000000">: </span><span style="color: #1C6277">boolean</span><span style="color: #000000"> = </span><span style="color: #0000FF">false</span><span style="color: #000000">;</span></div></code><a class='playground-link' href='https://www.typescriptlang.org/play/#code/DYUwLgBAlgzgIgewHYgFwQEYIaAhkiAXggDNdgYQBuIA'></a></pre>

#### number
As in JavaScript, all numbers in TypeScript are either floating point values or BigIntegers.
These floating point numbers get the type `number`, while BigIntegers get the type `bigint`.
In addition to hexadecimal and decimal literals, TypeScript also supports binary and octal literals introduced in ECMAScript 2015.

<pre class="shiki light-plus twoslash lsp" style="background-color: #FFFFFF; color: #000000"></div><div class='code-container'><code><div class='line'><span style="color: #0000FF">let</span><span style="color: #000000"> </span><span style="color: #001080"><data-lsp lsp='let decimal: number' >decimal</data-lsp></span><span style="color: #000000">: </span><span style="color: #1C6277">number</span><span style="color: #000000"> = </span><span style="color: #098658">6</span><span style="color: #000000">;</span></div><div class='line'><span style="color: #0000FF">let</span><span style="color: #000000"> </span><span style="color: #001080"><data-lsp lsp='let hex: number' >hex</data-lsp></span><span style="color: #000000">: </span><span style="color: #1C6277">number</span><span style="color: #000000"> = </span><span style="color: #098658">0xf00d</span><span style="color: #000000">;</span></div><div class='line'><span style="color: #0000FF">let</span><span style="color: #000000"> </span><span style="color: #001080"><data-lsp lsp='let binary: number' >binary</data-lsp></span><span style="color: #000000">: </span><span style="color: #1C6277">number</span><span style="color: #000000"> = </span><span style="color: #098658">0b1010</span><span style="color: #000000">;</span></div><div class='line'><span style="color: #0000FF">let</span><span style="color: #000000"> </span><span style="color: #001080"><data-lsp lsp='let octal: number' >octal</data-lsp></span><span style="color: #000000">: </span><span style="color: #1C6277">number</span><span style="color: #000000"> = </span><span style="color: #098658">0o744</span><span style="color: #000000">;</span></div><div class='line'><span style="color: #0000FF">let</span><span style="color: #000000"> </span><span style="color: #001080"><data-lsp lsp='let big: bigint' >big</data-lsp></span><span style="color: #000000">: </span><span style="color: #1C6277">bigint</span><span style="color: #000000"> = </span><span style="color: #098658">100</span><span style="color: #0000FF">n</span><span style="color: #000000">;</span></div></code><a class='playground-link' href='https://www.typescriptlang.org/play/#code/PTAEAEBcEMCcHMCmkBcoCiBlATABjwFAA2yoAJogMYCWAttEWgHYCutARorKALygBsAbmKkAFogAezNp259cEgGa5cZYSUih21JnACe0jl16hc7AIy5L60gHtKMRqFZG5p2wHYALF5ubt8GgBOpp8lrhMgkA'></a></pre>


