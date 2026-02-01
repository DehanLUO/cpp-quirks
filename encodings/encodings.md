# When Encodings Bite: A C++ Compilation Quirk with CP936

To handle common Chinese text encodings comfortably, my `~/.vimrc` includes:

```vim
set fecs=utf-8,gbk
```
This works well for editing—but not always for compiling.

Consider the following snippet from `./src/main.cpp`, saved in CP936 (a Windows alias for GBK):

![main.cpp](./assets/code.png)

A brief explanation of the intended logic:

- Declare a 16-bit unsigned integer variable and initialise it to 0.
- Increment the variable. Its value should now be 1.
- Output the variable’s value.

Yet when compiled with a default GCC invocation:

```bash
$ g++ --version
g++-15 (Homebrew GCC 15.2.0) 15.2.0
Copyright (C) 2025 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

$ g++ -o main ./src/main.cc
$ ./main
plan: 0
```

… we get `0` instead of `1`.

## What Went Wrong?

GCC assumes source files are encoded in UTF-8 unless told otherwise[^1]. CP936, however, is not UTF-8—and not even ISO 10646–compatible.

[^1]: [GCC online docs](https://gcc.gnu.org/onlinedocs/cpp/Character-sets.html#Character-sets-1): Source code character set processing in C and related languages is rather complicated. The C standard discusses two character sets, but there are really at least four.</br> The files input to CPP might be in any character set at all. CPP’s very first action, before it even looks for line boundaries, is to convert the file into the character set it uses for internal processing. That set is what the C standard calls the _source_ character set. It must be isomorphic with ISO 10646, also known as Unicode. CPP uses the UTF-8 encoding of Unicode.</br> The character sets of the input files are specified using the -finput-charset= option.</br> All preprocessing work (the subject of the rest of this manual) is carried out in the source character set. If you request textual output from the preprocessor with the -E option, it will be in UTF-8.</br> After preprocessing is complete, string and character constants are converted again, into the _execution_ character set. This character set is under control of the user; the default is UTF-8, matching the source character set. Wide string and character constants have their own character set, which is not called out specifically in the standard. Again, it is under control of the user. The default is UTF-16 or UTF-32, whichever fits in the target’s `wchar_t` type, in the target machine’s byte order. Octal and hexadecimal escape sequences do not undergo conversion; `'\x12'` has the value 0x12 regardless of the currently selected execution character set. All other escapes are replaced by the character in the source character set that they represent, then converted to the execution character set, just like unescaped characters.</br> In identifiers, characters outside the ASCII range can be specified with the ‘\u’ and ‘\U’ escapes or used directly in the input encoding. If strict ISO C90 conformance is specified with an option such as -std=c90, or -fno-extended-identifiers is used, then those constructs are not permitted in identifiers.

```bash
$ xxd ./src/main.cc
00000000: 2369 6e63 6c75 6465 203c 696f 7374 7265  #include <iostre
00000010: 616d 3e0a 0a69 6e74 206d 6169 6e28 696e  am>..int main(in
00000020: 7420 6172 6763 2c20 6368 6172 2a20 6172  t argc, char* ar
00000030: 6776 5b5d 2920 7b0a 2020 7569 6e74 3136  gv[]) {.  uint16
00000040: 5f74 2070 6c61 6e20 3d20 303b 2020 2f2f  _t plan = 0;  //
00000050: 20d3 8bd6 5c0a 2020 2b2b 706c 616e 3b0a   ...\.  ++plan;.
00000060: 0a20 2073 7464 3a3a 636f 7574 203c 3c20  .  std::cout <<
00000070: 2270 6c61 6e3a 2022 203c 3c20 706c 616e  "plan: " << plan
00000080: 203c 3c20 7374 643a 3a65 6e64 6c3b 0a0a   << std::endl;..
00000090: 2020 7265 7475 726e 2030 3b0a 7d0a 0a2f    return 0;.}../
000000a0: 2f20 7669 6d3a 2073 6574 2066 656e 633d  / vim: set fenc=
000000b0: 6370 3933 3620 3a0a                      cp936 :.
```

Inspecting the raw bytes reveals the culprit:

```
0000004c: 2020 2f2f 20 d38b d65c 0a
          ↑ ↑  ↑ ↑  ↑  ↑    ↑    ↑
   CP936: ␣ ␣  / /  ␣  計   謀    \n
   UTF-8: ␣ ␣  / /  ␣  . .  . \  \n
```

Here, the sequence ends with a backslash (`\x5c`) followed immediately by a newline (`\x0a`). According to the C++ standard (translation phase 2), this forms a _line-splicing_[^2] directive: the physical newline—and the backslash—are removed, and the next line is appended to the current one.

[^2]: ISO/IEC 14882:2020 §5.2 – Translation phases: 2. Each instance of a backslash character (`\`) immediately followed by a new-line character is deleted,splicing physical source lines to form logical source lines. Only the last backslash on any physical source line shall be eligible for being part of such a splice. Except for splices reverted in a raw string literal, if a splice results in a character sequence that matches the syntax of a universal-character-name, the behavior is undefined. A source file that is not empty and that does not end in a new-line character, or that ends in a new-line character immediately preceded by a backslash character before any such splicing takes place, shall be processed as if an additional new-line character were appended to the file.

Because the comment contains invalid UTF-8 (`d3 8b d6`), GCC skips over it as garbage—but still processes the `\` + `\n` as a splice. Consequently, the line:

```
00000056: 2020 2b2b 706c 616e 3b0a
          ↑ ↑  ↑ ↑  ↑ ↑  ↑ ↑  ↑ ↑
   CP936: ␣ ␣  + +  p l  a n  ; \n
   UTF-8: ␣ ␣  + +  p l  a n  ; \n
```

gets absorbed into the comment, never executed. The variable remains `0`.

## The Fix

Explicitly inform GCC of the source encoding:

```bash
$ g++-15 -finput-charset=CP936 -o main ./src/main.cpp
$ ./main
plan: 1
```

Now the preprocessor correctly interprets the entire file—including non-ASCII characters—and no spurious line splicing occurs.

## Demonstration

A minimal demo is included:

```bash
$ cd encodings/
$ make
... (build output) ...

=== C++ Encodings Quirk Demo ===
Unexpected behavior (default utf-8):
plan: 0

Expected behavior (-finput-charset=CP936 enabled):
plan: 1
```
