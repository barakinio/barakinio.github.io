---
title: "Turning decompilation into tokens, and back: how to reduce your token bill by not being a meatproxy"
description: Decompiled code costs 2 to 2.5 times the tokens of its source. I measured why across 9 tokenizers, trained a tokenizer on decompiled code, and tested how much cleaning the text saves.
image:
  path: /assets/decompilation-tokens/card.png
  width: 1200
  height: 630
  alt: Bar chart showing decompiled code costs 2.0 to 2.5 times the tokens of its original C source across six tokenizer families.
cover: /assets/decompilation-tokens/cost.png
---

In [part 1 of DecompBench](https://barakinio.github.io/decompbench/) I sent decompiled code to three frontier models. A Ghidra name like `FUN_1400016a0` is one word to a reverse engineer, but 7 tokens to GPT-4o’s tokenizer and 11 to Qwen 3.5’s. This post measures how much that costs, explains why it happens, and tests how much a tokenizer trained on decompiled code saves.

## What does decompiled code cost?

I ran the DecompBench corpus through 9 public tokenizers. For each program I compared the [decompiled code of its own functions](https://github.com/barakinio/decompbench/tree/main/baselines), without the C runtime the compiler links in, with its original C source. That is what “decompiled code” means in the rest of this post.

<img src="/assets/decompilation-tokens/cost.png" width="1344" height="774" alt="Bar chart of tokens for decompiled code divided by tokens for the original C source, by tokenizer family. Ghidra output costs 2.18 to 2.45 times the source and IDA output 2.01 to 2.30 times, against 1.86 and 1.75 times the length in bytes.">

<p class="chart-note">DecompBench decompiled code, 10 programs × 5 builds per decompiler, against each program's original C · 9 tokenizers in 6 families</p>

Most of the gap is extra text: the decompiled code is 1.75 to 1.86 times longer than the source. The rest is the tokenizer, which packs a byte of decompiled code 16 to 32% worse than a byte of C.

Newer, bigger vocabularies don’t change this: Llama 4’s 200k tokenizer lands within 1% of o200k. Claude’s and Gemini’s tokenizers aren’t published, but [Anthropic](https://platform.claude.com/docs/en/build-with-claude/token-counting), [Google](https://firebase.google.com/docs/ai-logic/count-tokens) and [OpenAI](https://developers.openai.com/api/docs/guides/token-counting) each have a token-counting API, which I didn’t use for this blog, because I’m chea- uh, I mean, because the open source ones convey the point.

## Where do the tokens go?

| Line | o200k | Qwen 3.5 | Gemma 4 | Trained, 64k |
| --- | --: | --: | --: | --: |
| `FUN_1400016a0(param_1,&local_48);` | 15 | 20 | 21 | 10 |
| `*(undefined8 *)(param_1 + 0x18) = 0;` | 17 | 18 | 18 | 10 |
| `uVar1 = (uVar1 >> 0xd ^ uVar1) * -0x3d4d51cb;` | 28 | 29 | 29 | 14 |
| `v17 = 0x9E3779B97F4A7C15uLL;` | 21 | 26 | 26 | 13 |
| `for (int i = 0; i < n; i++) {` | 15 | 15 | 15 | 14 |

o200k splits `local_48` into `local`, `_` and `48`. Qwen 3.5 and Gemma 4 give every digit its own token, so an address like `1400016a0` costs nine. In the last row we can see that normal C code is pretty much consistent across tokenizers.

<img src="/assets/decompilation-tokens/token-kinds.png" width="1344" height="554" alt="Stacked bars of the share of tokens by kind of text. Generated variable names are about 30% of tokens in Ghidra output and 18 to 22% in IDA output.">

<p class="chart-note">DecompBench decompiled code, 10 programs × 5 builds per decompiler · each token counted under the kind of most of its characters</p>

## Why do general tokenizers pack decompiled code so poorly?

Two reasons: what the tokenizer learned from, and how it cuts text before it learns anything.

<img src="/assets/decompilation-tokens/bytes-per-token.png" width="1344" height="762" alt="Dot plot of bytes per token by tokenizer family. Every family packs English prose best, then C source, then IDA output, then Ghidra output. The tokenizer trained for this post reaches 3.85 bytes per token on Ghidra output.">

<p class="chart-note">English prose: GPL-3.0, LGPL-2.1, Apache-2.0 and MPL-2.0 license texts (90 KB) · C source and decompiled code: DecompBench · families averaged</p>

**Training data (partly inferred).** A BPE tokenizer only gets tokens for strings that were common in its training text. Labs don’t publish that text, but their pretraining mixes are mostly natural language: [Llama 3’s](https://arxiv.org/abs/2407.21783) was 17% code. Decompiler output is very likely a tiny share of that code, and Ghidra’s dialect smaller still. My own runs agree: with the same split rule, a tokenizer trained on C saved 5% on Ghidra output, and one trained on Ghidra output saved 27.5%.

**Splitting rules (measured).** Before learning, every tokenizer here cuts text at boundaries designed for prose: letters apart from digits, and numbers in groups of three (OpenAI, Meta) or one digit at a time (Qwen, Gemma). Under those rules no vocabulary can hold `local_48` as one token, whatever the training data.

## Can a tokenizer trained on decompiled code do better?

Yes. Well, depends on your setup. To keep the test honest I trained on unrelated code: 16 open-source C libraries (zlib, Lua, Zstandard and others) built with GCC on Linux and decompiled with Ghidra, 23.6 MB in all. All tokenizers are byte-level BPE. The test set is still DecompBench: different programs, compiler and OS, and no IDA output in training.

<img src="/assets/decompilation-tokens/trained.png" width="1344" height="792" alt="Bar chart of the change in token count against o200k_base for five trained tokenizers. The 64k code-aware tokenizer trained on renamed decompiled code and C cuts Ghidra output 30.3%, IDA output 7% and original C 1.6%.">

<p class="chart-note">Trained on 23.6 MB of Ghidra output from 16 open-source libraries (GCC, Linux) · tested on DecompBench (MSVC, Windows) · o200k_base as shipped: 377,017 tokens Ghidra, 344,126 IDA, 33,064 C</p>

The best one has a third of o200k’s vocabulary and still wins on every kind of text.

**The split rule matters most.** Under GPT-4o’s rule, extending o200k found only 3,164 new merges, worth 1.8%. Keeping identifiers and hex literals whole is what unlocks the 27.5%.

**Ghidra’s dialect doesn’t transfer to IDA.** Trained only on Ghidra output, the tokenizer got worse on IDA output and on plain C. Mixing in C source fixed both.

**Raw addresses waste vocabulary.** The Ghidra-only tokenizer spent 4,039 entries on Linux `FUN_` addresses that never appear in a Windows binary. Renaming addresses before training frees that space.

## What if I clean the text instead?

This needs no training and works with API models too. I applied three rewrites in order:

<img src="/assets/decompilation-tokens/cleaning.png" width="1344" height="568" alt="Stacked bars of tokens saved by three rewrites: dropping function header lines, numbering address names and dropping IDA register comments. Savings are 4.8% and 9.4% for Ghidra output and 14.2% and 16.4% for IDA output.">

<p class="chart-note">DecompBench decompiled code, 10 programs × 5 builds per decompiler · as sent: 377,017 and 428,969 tokens for Ghidra, 344,126 and 403,952 for IDA (o200k, Qwen 3.5)</p>

The catches: the header line is DecompBench’s own format, `DAT_` renaming has to cover the whole prompt so globals still match the hex dump, and register comments may help a model. I haven’t tested whether answers get worse.

## So what does this mean?

Well, you can’t just swap out the tokenizer of an existing LLM, not even one you’re self-hosting. The model learned an embedding for every token in its vocabulary. Change the tokenizer and it gets token IDs it never learned, so you’re essentially speaking a different language than the one it was trained on. Fixing that means retraining: around 50B tokens in [Dagan et al.](https://arxiv.org/abs/2402.01035)’s experiments. You could append your Ghidra/IDA tokens to a self-hosted model’s tokenizer, but that will help you only so much: under o200k’s split rules it saved 1.8% here. Essentially, a custom tokenizer only really pays off if you’re training a new model from scratch, or can afford that much retraining. But even if you can’t, the key takeaway is that normalizing your decompilation and removing redundant tokens matters a lot. Who wouldn’t want to save 5 to 20% of their tokens?

## Sources

- DecompBench: [repository](https://github.com/barakinio/decompbench) and [part 1 write-up](https://barakinio.github.io/decompbench/)
- Dagan, Synnaeve, Rozière. [Getting the most out of your tokenizer for pre-training and domain adaptation](https://arxiv.org/abs/2402.01035). ICML 2024.
- Schmidt et al. [Tokenization Is More Than Compression](https://aclanthology.org/2024.emnlp-main.40). EMNLP 2024.
- Minixhofer, Ponti, Vulić. [Zero-Shot Tokenizer Transfer](https://arxiv.org/abs/2405.07883). NeurIPS 2024.
- Herold et al. [Vocabulary Customization for Efficient Domain-Specific LLM Deployment](https://arxiv.org/abs/2509.26124). arXiv 2025.
- Feng et al. [ReF Decompile](https://arxiv.org/abs/2502.12221). arXiv 2025.
- Tan et al. [LLM4Decompile](https://arxiv.org/abs/2403.05286). EMNLP 2024.
- Armengol-Estapé et al. [SLaDe](https://arxiv.org/abs/2305.12520). CGO 2024.
- Singh, Strouse. [Tokenization counts: the impact of tokenization on arithmetic in frontier LLMs](https://arxiv.org/abs/2402.14903). arXiv 2024.
- Anthropic. [Token counting](https://platform.claude.com/docs/en/build-with-claude/token-counting).
- Tokenizer files: o200k_base and cl100k_base from the tiktoken-rs crate (SHA-256 matches OpenAI’s published files), Qwen 3.5, Llama 3, Gemma 4 and DeepSeek-Coder vocabularies from the llama.cpp repository run through `llama-tokenize`, Llama 4 from Meta’s llama-models package, DeepSeek V3 from LiteLLM’s bundled copy, Tekken from the mistral-common package.
