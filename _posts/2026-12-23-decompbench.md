---
title: Can LLMs turn decompiler output back into source code?
description: I gave three LLMs the decompiler output of ten small C programs and asked for the source code back. Gemini and Opus tie for first, Sol trails.
cover: /assets/decompbench/scores.png
cover_phone: /assets/decompbench/scores-phone.png
image:
  path: /assets/decompbench/card.png
  width: 1200
  height: 630
  alt: Bar chart of structural similarity to the original C. Gemini 4 Neon 76.4%, Claude Opus 5.6 76.3%, GPT-6.2 Sol 67.3%.
---

**TL;DR:** Gemini and Opus tie for first, and Sol trails.

<picture>
  <source media="(max-width: 600px)" srcset="/assets/decompbench/scores-phone.png" width="1080" height="1233">
  <img src="/assets/decompbench/scores.png" width="1808" height="840" alt="Bar chart of structural similarity to the original C. Gemini 4 Neon 76.4%, Claude Opus 5.6 76.3%, GPT-6.2 Sol 67.3%, IDA output with no model 40.6%, Ghidra output with no model 34.7%. The average wrong program gets 42.0%.">
</picture>

Anyone who's been around the RE scene knows how much the landscape has changed over the past few years. From IDA-MCP and AI-assisted reverse engineering, to full-on agentic AI systems that reverse complete binaries. As someone who created such a system himself, I admit that with each model release, the urge to switch to the newer, shinier model is strong.
However, relying on the published benchmarks to choose a model for RE work is... optimistic. Everyone already knows how much the labs overfit to the benches, that the benches suffer from data leakage, and so on. The best benchmark is the one you created yourself - which tests on your own data and on your own workflows. But for those who just want a quick answer on which model is king when it comes to turning decompilation back into source code, I made this benchmark.

## The data

When it comes to models, everything starts and ends with data. Garbage in, garbage out, as they say. The idea of the benchmark is to take source code, compile it, decompile it, give that to an LLM and see how closely it can recreate the source code. But for that I need:

1. challenging source code that will not be trivial to recreate from decompilation
2. a way to tell if the code the LLM spat out actually works
3. a way to tell if it recreated the code I gave the compiler in the first place

Points 2 and 3 sound like the same thing. Here's a small example of why I ended up separating the two.

The first binary in the bench has a function that decodes a varint. It returns the number of bytes it consumed, or 0 if it failed. There's exactly one place in the entire program that calls this function, and [this is what it does with the return value](https://github.com/barakinio/decompbench/blob/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p00_calib/src/main.c).

```c
used = calib_varint_decode(buf, m, &val);
if (used == 0) {
    puts("ERR varint");
    return 3;
}
```

In two of its answers, Sol decided the return type was a `bool`. Did it get it wrong? Well, if you asked me what the function returns, yes. If you ran the two executables side by side, good luck figuring it out. The only function that calls the decoder, `main()`, checks whether it succeeded and ignores the byte count.

And this is the easy binary.

## What did I compile?

I could've taken a few open source projects off GitHub and compiled those. The problem is that if a model recognizes a piece of code and can reproduce the rest of the file from memory, then the whole point of making this bench goes away.

So I had DeepSeek V4.1 Flash 1214 Free generate ten small C programs for this bench. I wanted to be able to point at each one and say what would make it a pain to RE. Hence the somewhat odd collection of command line utilities.

| Binary | What it does | What I wanted to see the model recover |
|---|---|---|
| [calib](https://github.com/barakinio/decompbench/tree/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p00_calib/src) | Takes a hex string, decodes a varint and hashes the input | The sanity check. Can it even get the constants and the error cases right? |
| [wire](https://github.com/barakinio/decompbench/tree/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p01_wire/src) | Encodes and decodes a binary message format | Flags packed into a byte, variable length fields, a CRC and all the ways a packet can be malformed |
| [vm](https://github.com/barakinio/decompbench/tree/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p02_vm/src) | Assembles and executes a little stack-based VM with 30 opcodes | The instruction set, dispatch loop, stack, locals, calls and jumps |
| [crypt](https://github.com/barakinio/decompbench/tree/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p03_crypt/src) | Implements a toy block cipher and modular exponentiation | What the compiler did to arithmetic on integers wider than a register |
| [obj](https://github.com/barakinio/decompbench/tree/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p04_obj/src) | Implements a small object system in C | Handwritten vtables, indirect calls, reference counting and objects that hold other objects |
| [exc](https://github.com/barakinio/decompbench/tree/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p05_exc/src) | Evaluates expressions and reports where an error occurred | `setjmp` / `longjmp`, Windows SEH and a rather unpleasant way of handling a bad memory access |
| [sched](https://github.com/barakinio/decompbench/tree/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p06_sched/src) | Schedules tasks on Windows fibers and prints a trace | Priorities, tasks going to sleep and execution resuming in a different fiber |
| [gc](https://github.com/barakinio/decompbench/tree/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p07_gc/src) | Allocates objects, links them together and runs a mark-and-sweep garbage collector | Which pointers keep an object alive, including when the objects point at each other |
| [dsp](https://github.com/barakinio/decompbench/tree/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p08_dsp/src) | Runs FIR and IIR filters and an FFT | Fixed-point math, signed shifts, rounding and saturation |
| [pack](https://github.com/barakinio/decompbench/tree/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p09_pack/src) | Compresses and decompresses a stream of bytes | LZ matching, canonical Huffman codes and reading and writing individual bits |

Now, anyone who's ever pressed F5 on a debug build and then on the release build of the same code knows how different the two can look. So I compiled each of these five times using MSVC 14.50 for Windows x64.

| Build | What changed |
|---|---|
| B0 | Debug build, optimizations off (`/Od`). I also used this build to generate the expected outputs. |
| B1 | Optimizations on (`/O2`), with debug information generated. |
| B2 | Same optimization level, without generating the debug information. |
| B3 | Whole-program optimization and link-time code generation. The linker can throw away unused code and fold identical functions together. |
| B4 | B3 with additional hardening, including stack cookies and Control Flow Guard. |

Before anyone asks, no, I didn't let the decompilers load the PDB :) I made a temporary copy of each PE and zeroed out the debug directory before handing it to either decompiler. B1 and B2 are therefore a much less interesting comparison than handing one tool a PDB and seeing how well it does against the other one. For most programs the two listings come out nearly identical, so think of this as closer to four builds than five.

I now had 50 binaries. I ran each one through IDA Pro 9.5 with Hex-Rays using `idalib`, and through Ghidra 11.4.2 using its headless analyzer. I exported the pseudo-C for the whole program. That's 100 inputs, but still only ten different programs.

## What do you actually give the LLM?

What went into the actual run was the full decompilation from one decompiler, a short description of how to invoke the program and what its inputs, outputs and exit codes look like, and some additional information extracted from the PE. This included the imports, sections, short strings, hex dumps with addresses, possible pointers to strings and some disassembly around calls that looked like they used format strings.

Here's a bit of what I gave the model for the unoptimized VM build from IDA. The full prompt is 2,469 lines long, so I've skipped a few :)

```text
Reconstruct the complete C source code of the program so that it behaves
identically to the original binary.

[...]

Slot VA -> target VA, text, next eight bytes at slot+8 (hex, little endian).
140005270 -> 140007000 "halt"  00000000 00000000
140005280 -> 140007008 "push"  01000000 01000000
140005290 -> 140007010 "push16"  02000000 02000000

[...]

    p02_vm asm
    p02_vm run

`asm` reads text from stdin and writes raw bytecode to stdout. Each line can
contain a label ending in `:`, a lowercase mnemonic and an optional operand.
Operands are integers or labels. Comments start with `;` or `#`.
`run` reads bytecode and prints unsigned decimal integers, one per line.

[...]

    v15 = *(unsigned __int8 *)(v8 + a1);
    ++v8;
    switch ( v15 )
    {
      case 0:
        return 0;
      case 1:
        if ( v8 + 1 > a2 )
          return 1;
        if ( v5 >= 0x100 )
          return 2;
        v28[v5++ + 16] = *(unsigned __int8 *)(v8 + a1);
        ++v8;
        continue;
```

See the first `01000000` next to `push`? That's 1 in little endian. Now look at `case 1`. It reads a byte and pushes it onto the stack. The decompilation tells you what the instruction does. The table in the PE even gives you its name.

The instructions were to return a single C11 file that compiles with MSVC x64 and behaves exactly like the original. No compiling it, no running it, no asking for xrefs, no feeding the compiler errors back to the model. In my own system I'd absolutely let the agent do some, if not all of those things. For this test I wanted to know what it could figure out from the data I gave it on the first go.

## How do you grade a decompilation?

Remember the varint decoder? I grade each answer twice.

**Does it work?** I compile it with MSVC and feed it the same inputs I gave the original. The exit code and every byte of stdout have to match on every test. I had 439 hand-picked cases across the ten programs and another 10,000 fuzz cases per program. The fuzzer repeats itself, so depending on the program that's between 6,911 and 9,970 distinct inputs.

Passing all of that means the tests didn't find a difference. It doesn't mean there isn't one. To see what could slip through, I planted bugs in the original programs and ran the tests again. These three passed every one of those cases:

- The VM's stack limit is off by one.
- The VM's assembler gets jump targets above 255 wrong.
- `release` in the object system accepts extra arguments it should reject.

The assembler tests also never used `push16` or `dup`. So I wrote another 2,481 cases that go after the limits, the error paths and the instructions I'd missed, and ran all 900 answers through them. That caught two answers that had passed everything before. I'll get to those.

**Did I get my code back?** This is where returning a `bool` instead of a byte count can cost you points. I parse the original C and the model's answer with Tree-sitter, score five things and take a weighted average.

| What I compare | Weight | Roughly what I'm looking for |
|---|---:|---|
| Syntax tree | 30% | Do the expressions and statements have the same shape? Can the functions be matched up? |
| Control flow | 25% | Where are the branches, loops and returns, and how are they connected? |
| Local data flow | 15% | Where does a value come from and how is it used later in the function? |
| Types | 15% | What do the arguments, return values, local declarations and struct fields look like? |
| Constants | 15% | Did the literals come back? If it's a lookup table, are neighboring values still next to each other? |

Before scoring, I rewrite both sides so that two habits don't matter: whether a loop variable is declared inside the `for`, and whether functions have prototypes. More on why in a minute.

For most of these I count how many times a particular feature occurs on each side and look at the overlap. If the original has four instances of something and you have six, you get credit for four. I also compare functions individually for part of the syntax score. Doing everything per function would be a great way of penalizing a model for the compiler's decision to inline a function.

Guessing that I called a variable `i` doesn't earn you points.

I'm ranking the models by structural similarity. I can measure it even if the code doesn't compile. A score of 75% doesn't mean the model passed 75% of the tests or recovered 75% of the original lines of code. [Here's the scorer](https://github.com/barakinio/decompbench/blob/f66c8b62bd036813c356a9c11c1abf6db3218581/harness/structure.py) if you want to argue with the weights.

## How well do IDA and Ghidra do on their own?

This seemed like a reasonable question to ask before going any further. So I fed the decompilation itself into the same scorer.

I immediately ran into another issue. I was comparing a tiny varint decoder to a listing containing, among other things, a good chunk of the Microsoft C runtime. The LLM was free to throw all of that away.

I relinked the original object files with a linker map, verified that the addresses and bytes in the code section matched the original, and used the map to pick out the functions belonging to my program. I kept the decompiler's output for those functions as is. The models never got the map, the original names or the filtered listing.

| What I scored | IDA | Ghidra |
|---|---:|---:|
| Everything the decompiler exported | 35.97% | 23.35% |
| Just the application functions | 40.64% | 34.74% |
| GPT-6.2 Sol | 67.45% | 67.20% |
| Gemini 4 Neon | 76.35% | 76.49% |
| Claude Opus 5.6 | 76.24% | 76.38% |

IDA beat Ghidra on 49 out of 50 binaries when scoring the application functions directly. After passing the output through Gemini, the difference between the two averages was **0.14 percentage points**. I thought maybe the differences were just cancelling each other out. If you take the absolute difference for each binary and then average those, you get 5.91 points for the raw listings, 1.48 for Sol, 1.62 for Gemini and 1.90 for Opus.

Would I choose an RE tool based on this table? No. For starters, I'm feeding IDA and Ghidra pseudo-C to a C parser. It reported parse errors in 31 of the 50 filtered IDA listings and two of the Ghidra ones. The models also got the extra information from the binary and the command line contract. And if you use IDA or Ghidra for a living, you probably do a little more than export the entire decompilation and close the database.

### What does a wrong answer score?

There's one more number you need before looking at the models. What do you get for handing in the wrong program entirely?

I took each of the ten originals and scored it as if it were an answer for each of the other nine. The average was **42.0%**. The garbage collector gets 62.7% as an answer for the object system. Sol's actual answers for the object system average 60.94%.

So zero is not where this scale starts. Small C programs have a lot in common to begin with, and these ten were all written by the same model, which probably pushes the number up further. A 75% is a lot better than a wrong answer, but it's not three quarters of the way from nothing to perfect.

It also means that the raw listings, at 40.64% for IDA and 34.74% for Ghidra, score below the average wrong program. That doesn't make them useless. The wrong program is at least clean C in the same style as the original, while the listings are full of decompiler syntax. The scorer cares about that. You, reading the listing, care a lot less.

## So which model is king?

Each model got three shots at each of the 100 prompts, starting fresh every time. I kept all 900 answers.

| | Sol | Gemini | Opus |
|---|---:|---:|---:|
| Structural similarity | 67.32% | **76.42%** | **76.31%** |
| Syntax tree | 62.53% | **74.14%** | 71.55% |
| Control flow | 70.37% | 72.93% | **77.41%** |
| Local data flow | 57.54% | 65.07% | **69.31%** |
| Types | 69.95% | **85.64%** | 81.65% |
| Constants | 79.00% | **88.96%** | 85.64% |
| Passed every test | 298/300 | **300/300** | 298/300 |
| Harness | Codex CLI | Hermes subagents | Claude Code subagents |
| Reasoning effort | High | High | Medium |

It's a tie. Gemini is ahead of Opus by about a tenth of a point, which is nothing. Sol is clearly behind both. Now look at the rest of the table.

Gemini won three of the five categories. Opus made up the difference on control flow and local data flow. Averaging the three answers for each prompt, Opus came out ahead on 54 prompts and Gemini on 46. Opus beat Sol on all 100.

The last two rows matter too. Each model ran in a different harness, and not all at the same reasoning effort. This compares three setups, not just three models.

<picture>
  <source media="(max-width: 600px)" srcset="/assets/decompbench/programs-phone.png" width="1080" height="2061">
  <img src="/assets/decompbench/programs.png" width="1808" height="1260" alt="Mean structural similarity by program. Gemini leads clearly on the object system, garbage collector and DSP, and by a hair on the wire format. Opus leads on the other six.">
</picture>

Four answers out of 900 failed a test, and two of those are worth a look. Both are Opus, on the B1 build of the VM from IDA. The original assembler refuses numbers that start with a sign:

```c
if (s[0] == '\0' || s[0] == '-' || s[0] == '+') return 0;
```

The compiler turned those three comparisons into a single bit test, and this is what the model got to see:

```c
if ( v50 <= 0x2Du )
{
  v51 = 0x280000000001LL;
  if ( _bittest64(&v51, v50) )
    goto LABEL_122;
}
```

Bits 0, 43 and 45 are set. That's the null terminator, `+` and `-`. Two of the three Opus attempts found the `-` and missed the `+`, so their assembler happily accepts `push +1`. The third attempt got all three. The original tests never tried a plus sign.

The other two are Sol, on the expression evaluator. They get the right error but report the wrong position for it. The original tests had already caught both.

My favorite example is [obj](https://github.com/barakinio/decompbench/blob/f66c8b62bd036813c356a9c11c1abf6db3218581/programs/p04_obj/src/core.c). Gemini beat Opus on every single build of this program, with both decompilers. On average it scored 78.43% vs. 67.61% for Opus and 60.94% for Sol.

Take the first answer from each model on [B0 with IDA](https://github.com/barakinio/decompbench/blob/f66c8b62bd036813c356a9c11c1abf6db3218581/prompts/p04_obj/B0/ida.md). All three figured out that there's a vtable, a reference count and a pointer to the object's state. That's already pretty useful. Now look at how you create an object.

```c
/* Original, signatures only */
obj_device *obj_new_scale(int64_t k)
obj_device *obj_new_offset(int64_t k)
obj_device *obj_new_accum(void)
obj_device *obj_new_mix(obj_device *a, obj_device *b)

/* Gemini */
static Obj *new_scale(int64_t k)
static Obj *new_offset(int64_t k)
static Obj *new_accum(void)
static Obj *new_mix(Obj *a, Obj *b)
```

Opus noticed that three of those objects are basically a value and a different set of function pointers. So it rolled their creation into one function, `value_device_new(const DeviceOps *ops, long long value)`. Sol did something similar. Again, perfectly reasonable code. Gemini's version is almost line for line what was there as far as those signatures are concerned.

## How much of this is just the way you write C?

An early draft of this scorer had Opus winning by 2.60 points. Then I looked at how everyone declares a loop variable.

```c
for (int i = 0; i < n; ++i) { /* ... */ }
```

vs.

```c
int i;
for (i = 0; i < n; ++i) { /* ... */ }
```

I went looking for the first form in the original programs. Zero. A simple pattern matched it in about 3% of Opus's loops, 72% of Sol's and 81% of Gemini's.

So in that draft, Opus was getting points for sharing a habit with the original author. I took copies of the sources and the answers, moved those declarations outside the loop and [scored the code again](https://github.com/barakinio/decompbench/blob/f66c8b62bd036813c356a9c11c1abf6db3218581/results/loop-style.json).

| | Sol | Gemini | Opus |
|---|---:|---:|---:|
| As submitted | 64.98% | 73.19% | 75.78% |
| Moving the declarations | 66.76% | 75.48% | 75.91% |

**The gap between Opus and Gemini went from 2.60 points to 0.44.** Just by changing where you declare a variable.

That was a quick regex, but it was enough to convince me the scorer was wrong. So I fixed it properly. The scorer now moves loop declarations and drops prototypes on both sides before comparing anything, and I regraded all 900 answers. Nobody got a second attempt.

| | Sol | Gemini | Opus |
|---|---:|---:|---:|
| Early draft of the scorer | 64.98% | 73.19% | 75.78% |
| Fixed scorer, the official result | 67.32% | 76.42% | 76.31% |

The compiled code is still exactly what the model wrote. I only rewrite the text I score. Other habits still count for something, so don't read too much into small differences.

And who picked the coding conventions in the original programs? DeepSeek did. That's something I'd want to know before looking at a DeepSeek score on this particular dataset.

There's also the small matter of having ten programs. Compiling the same ten programs five different ways, running two decompilers and asking three times gives you a lot of numbers. You still have ten programs. If I resample whole programs and keep all their builds and attempts together, the approximate 95% interval for the Opus minus Gemini difference runs from -3.52 to +2.99 points. That range is centered almost on zero, so **Opus and Gemini are tied**. Change the mix of programs and I wouldn't be particularly surprised if the two swapped places. Sol is a different story. It trails both of them by a margin that stays well clear of zero when I do the same resampling.

So, am I going to switch the model in my RE system based on a tenth of a point? I'd start by looking at which of these binaries actually resembles the stuff I'm working on. If most of my day involved recovering object layouts and figuring out indirect calls, I'd be a lot more interested in what happened on `obj` than in who won the varint decoder.

## Final notes

I put the [prompts, reference sources, test cases and scoring harness](https://github.com/barakinio/decompbench) together so you can run this against your own model. You don't need a copy of IDA or Ghidra to do it. The similarity score only needs Python. The pass/fail tests need MSVC on Windows, and they run whatever the model wrote, so use a VM you can throw away. It's all under the MIT license. [Here are the individual scores](https://github.com/barakinio/decompbench/blob/f66c8b62bd036813c356a9c11c1abf6db3218581/results/attempts.json) if you just want to play around with the numbers. The 900 answers themselves aren't in the repo, so you can't check the bits of model code I quoted against it.

This is v1, and ten small C programs only get you so far. Here's what I'd like to add in v2:

- **More complex binaries.** Bigger programs, with more functions that depend on each other.
- **Obfuscation.** Control flow flattening, opaque predicates, encrypted strings and the rest of the stuff that makes you sigh when you open a binary.
- **LLVM.** Everything here was compiled with MSVC. I want to see what changes when the same source goes through Clang.
- **More languages and architectures.** C++ and Rust, and ARM64 next to x64.
- **The same setup for every model.** One harness and one reasoning effort, so the comparison is only about the model.
