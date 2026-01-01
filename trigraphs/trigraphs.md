# An Unintended Conversation with the Past: A C++ Trigraph Cautionary Tale

_A single mistimed keystroke thrust me into an unexpected dialogue with a long-forgotten relic of last-century programming standards._

It is my habit to annotate code I do not immediately understand with comments such as:

```cpp
// Question ???
function_i_do_not_get();
```

One afternoon, while typing the final question mark, I released the `Shift` key a fraction too early. The result was:

```cpp
// Question ??/
function_i_do_not_get();
```

This seemingly trivial typo—nestled safely within a comment—had a profound and baffling consequence: the call to `function_i_do_not_get();` vanished entirely from the compiled program, triggering a cascade of inexplicable failures throughout my project. Nearly an hour of debugging elapsed before I realised I had inadvertently invoked a decades-old language feature known as __trigraphs__.

Consider the following example from `./src/main.cpp`:

![main.cpp](./assets/syntax_highlighting_in_vim.png)

Intuitively, one would expect the program to produce:

```text
Hello, World!
Jan  1 2026
```

And indeed, this is precisely what happens under __C++17__ and later standards. However, under __C++98__, __C++03__, __C++11__, and __C++14__, the behaviour is dramatically different. Inspection of the generated assembly reveals no trace of the `"Hello, World!"` string—and consequently, the program emits no such output.

```bash
$ g++ -S -std=c++14 -o quirk.s ./src/main.cpp
$ grep -A2 -B2 "\.asciz|\.string" quirk.s
	.section	__TEXT,__cstring,cstring_literals
L_.str:                                 ## @.str
	.asciz	"Jan  1 2026"

.subsections_via_symbols
$ g++ -std=c++14 -o quirk quirk.s
$ ./quirk
Jan  1 2026
```

The explanation lies in __ISO/IEC 14882:2014__ (C++14). Section 2.4 "Trigraph
sequences" states:

> Before any other processing takes place, each occurrence of one of the following sequences of three characters ("trigraph sequences") is replaced by the single character indicated in Table 1.

 Table 1 --- Trigraph sequences

| Trigraph | Repleasement | Trigraph | Repleasement | Trigraph | Repleasement |
| -------: | :----------- | -------: | :----------- | -------: | :----------- |
| `??=`    | `#`          | `??(`    | `[`          | `??<`    | `{`          |
| `??/`    | `\`          | `??)`    | `]`          | `??>`    | `}`          |
| `??'`    | `^`          | `??!`    | `\|`         | `??-`    | `~`          |

Thus, the line `// Output "Hello, World!" ??/` is transformed by the preprocessor into `// Output "Hello, World!" \`.

This interacts critically with another rule from section 2.2 of the standard:

> 2. Each instance of a backslash character (\\) immediately followed by a new-line character is deleted, splicing physical source lines to form logical source lines.

The backslash introduced by the trigraph, followed by the newline, causes the subsequent line to be spliced into the comment. The compiler therefore sees:

```cpp
// Output "Hello, World!" std::cout << "Hello, World!" << std::endl;
```

The output statement has been silently absorbed into the comment—rendered inert.

This behaviour persisted through the 1998, 2003, and 2011 editions of the C++ standard. Fortunately, the foreword to __ISO/IEC 14882:2017__ announced its demise:

> This fifth edition cancels and replaces the fourth edition (ISO/IEC 14882:2014), which has been technically revised.  
> The main changes compared to the previous edition are as follows:
> - expression evaluation order is specified in more cases
> - removal of trigraphs

As expected, compiling the same code under C++17 preserves the `"Hello, World!"` string and yields the correct output:

```bash
$ g++ -S -std=c++17 -o expected.s ./src/main.cpp
$ grep -A2 -B2 "\.asciz\|\.string" expected.s
	.section	__TEXT,__cstring,cstring_literals
L_.str:                                 ## @.str
	.asciz	"Hello, World!"

L_.str.1:                               ## @.str.1
	.asciz	"Jan  1 2026"

.subsections_via_symbols
$ g++ -std=c++17 -o expected expected.s
$ ./expected
Hello, World!
Jan  1 2026
```

## Demonstration

A demonstration of this quirk is included in this repository. To try it yourself:

```bash
$ cd trigraphs/
$ make
... (build output) ...

=== C++ Trigraphs Quirk Demo ===
Unexpected behavior (C++14, trigraphs enabled):
Jan  1 2026

Expected behavior (C++17, trigraphs removed):
Hello, World!
Jan  1 2026
```

---

This story serves as a gentle reminder: even the most innocuous-looking comments can harbour ghosts of standards past. In modern C++, however, we may finally lay trigraphs to rest—where they belong.
