# Roberts.CS1.C

**English** | [Italiano](README.it.md)

## About this repository

<img src="images/cover.jpg" alt="Cover of The Art and Science of C by Eric S. Roberts" width="200" align="right">

This is a fork of [xuehao/Roberts.CS1.C](https://github.com/xuehao/Roberts.CS1.C). It packages the `cslib` library that Eric Roberts wrote for his textbooks *The Art and Science of C: A Library-Based Approach* and *Programming Abstractions in C: A Second Course in Computer Science*, so that it can be built with `gcc` and `make` as a static library, `libcs.a`. The library sources are by Eric Roberts (the file headers are dated 1994); the makefiles, the repository layout and the README below, written in English and Chinese, are by xuehao (December 2019). The repository carries a GPL-3.0 `LICENSE` file.

What the repository contains:

- `cslib/`: the library, 6 `.c` files and 7 headers, with the `Makefile` that builds `libcs.a` and collects it, together with the headers, in a `root` folder (`root/lib` and `root/include/cs`).
  - `genlib`: basic definitions (`bool`, `string`, memory allocation, error reporting).
  - `simpio`: simplified reading of input.
  - `strlib`: strings as an abstract type.
  - `random`: pseudo-random numbers.
  - `graphics`: drawing of lines and arcs. This implementation does not open a window: it writes a PostScript file named `graphics.ps`.
  - `exception`: an exception handling mechanism for C.
  - `gcalloc.h`: a stub interface for a garbage-collecting allocator, which is not part of the library.
- `test-cslib/`: `house.c`, a program that draws a frame house with the graphics library, and a `Makefile` with the compiler and linker options needed to use the installed library.
- `archive.zip` (249 files): the original distribution of the library, version 3.1 according to its `VERSION` file. It holds the implementations for the various platforms (`standard`, `simplified`, `unix-xwindows`, `mac-think-c`, `pc-borland`, `pc-turbo`), a `documents` folder with 8 text files and a `programs` folder with 90 `.c` example programs for chapters 2 to 17 of *The Art and Science of C*. The files in `cslib/` have the same names as those of its `standard` folder.

The build and usage steps are in the original README below.

Build check (29 December 2026, MinGW gcc 15.2 and `mingw32-make` on Windows, run from a POSIX shell). The original `Makefile` of `cslib` failed with a plain `make`: gcc 15 uses the C23 standard by default, where `bool` is a keyword, and `genlib.h` defines its own `bool` type. In this fork the `Makefile` now passes `-std=gnu11`, and `make` builds `libcs.a` and the `root` folder; `house.c` then builds with the `Makefile` of `test-cslib` and, when run, writes `graphics.ps`. The 90 example programs in `archive.zip` pass a syntax check (`gcc -std=gnu89 -fsyntax-only`) with the headers of `cslib`; they were not linked or run, and the other implementations in the archive were not built. No other file was changed.

On 30 December 2026 the library was built again with the same tools, and three programs were run with it: `house.c` of `test-cslib`, and two of the example programs of `archive.zip`, `calendar.c` (chapter 5) and `piglatin.c` with its `scanner.c` (chapter 10), compiled with `gcc -std=gnu89` and linked with `libcs.a`.

| | |
|---|---|
| <img src="images/make-cslib.png" alt="Output of make in the cslib folder: the six sources are compiled, libcs.a is created and moved into root/lib" width="460"><br>`make` in `cslib`: it builds `libcs.a` and the `root` folder | <img src="images/house.png" alt="Line drawing of a house with a door and four windows" width="300"><br>The drawing made by `test-cslib/house.c`, converted to an image from the `graphics.ps` file that the program writes |
| <img src="images/example-programs.png" alt="Console output of calendar.c, which prints the calendar of a year, and of piglatin.c, which translates a line into Pig Latin" width="330"><br>Two example programs of the archive that use `simpio`, `strlib` and `genlib`: `calendar.c` and `piglatin.c` (the calendar is cut after February) | |

The cover is a small reproduction, shown only to identify the book; it belongs to its publisher and is not covered by the license of this repository.

---

Library source code for the Eric Roberts texts, *The Art and Science of C: A Library-Based Approach* and *Programming Abstractions in C: A Second Course in Computer Science*.

**《C语言的科学和艺术》** 与 **《C程序设计的抽象思维》** 两本书用到的库。

## How to build the library? 如何编译库文件？

Follow these steps to build a personal root system, which don't need system permission, and generate a static library called `libcs.a` for the upper two books.

按如下步骤，创建一个个人 `root` 系统（避免系统权限）以及两本书中用到的 `libcs.a` 静态库。

Download this repo to your folder.

下载该仓库到个人电脑。

```shell
$ git clone https://github.com/xuehao/Roberts.CS1.C.git
```

Switch to the folder `cslib`. Use `make` to build the library.

进入 `cslib` 文件夹。执行 `make` 命令，生成库文件。

```shell
$ cd Roberts.CS1.C && cd cslib
$ make
```

If succeed, you'll find a folder called `root`. Copy the `root` folder to your home directory.

如果成功，此时会生成一个 `root` 文件夹。复制 `root` 文件到个人目录。

```shell
$ mv root ~
```

## How to connect the library? 如何连接库文件？

Package all the options for the compiler and the linker used while building the C program into the general `Makefile`.

把构建C程序用到的编译器选项和连接器选项打包放进通用 `Makefile` 中。

```
CC = gcc
CFLAGS = -I${HOME}/root/include/cs -g -Wall -std=gnu11 -O3
LDLIBS = -L${HOME}/root/lib/ -lcs -lm
```

Use the general `Makefile` in the `test-cslib` folder to build the `house.c` program and to see how to connect the library.

使用 `test-cslib` 中的通用 `Makefile` 文件编译 `house.c` 测试程序，看看如何连接库文件。

```shell
$ cd .. && cd test-cslib
$ make house
$ ./house
```

This will produce a data file called `graphics.ps`.

此时会生成名为 `graphics.ps` 的数据文件。
