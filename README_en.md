# jemalloc for Pascal

> **Z-series open-source navigation**: this project is part of the Z-series open-source ecosystem. Project entry [zpascal.net](https://zpascal.net/) · Capability and download overview [zpascal.net](https://zpascal.net/) · Desktop workbench [Z-Studio](https://zpascal.net/zstudio.html) · GitHub [@PassByYou888](https://github.com/PassByYou888) · Feedback [Issues](https://github.com/PassByYou888/jemalloc4p/issues)

> Chinese version: [README.md](README.md) | English version: [README_en.md](README_en.md)

> **Development philosophy: human-centered, AI-assisted.** All of Lao Zhang's projects follow this principle: without AI, people can still competently take over and continue the existing development. For example, you can take a repository's code and carry on development completely independently of AI, relying on the source code, documentation and standard engineering workflows; AI is a force that accelerates development, not a barrier to taking over a project.

jemalloc for Delphi/FPC (Windows / Linux / ROS)

---

## Supported systems

- ARM Linux
- MIPS Linux
- IA32 Linux
- X64 Linux
- win32
- win64
- server2012
- server2016
- server2019
- ROS

---

## Supported compilers and IDEs

- Delphi XE10 and later
- FPC
- CodeTyphon

---

## Why jemalloc4p was made

- **fpc-jemalloc**: a known open-source FPC library, but it is unfriendly to Delphi and ships no Windows DLLs — **it is an open-source jemalloc library without Delphi support, so it does not really serve Delphi users.**
- **FastMM5**: a native memory-manager library that I have always liked, but its FPC and cross-platform support is poor.
- My open-source projects **ZServer4D / ZAI / zAnalysis** have a real memory-manager problem when they are built with FPC.
- **jemalloc** is currently the best attachable memory-manager library for FPC programs.

---

## Build checks

- Before building, it is advisable to pull https://github.com/jemalloc/jemalloc and compare the function prototypes in `jemalloc.h`.
- If a prototype has changed, jemalloc may have made a revolutionary update; file an issue or refactor `jemalloc4p.pas` against the new prototype yourself.

### Windows: the following DLLs are prebuilt

- 32-bit systems use **jemalloc_IA32.dll**
- 64-bit systems use **jemalloc_X64.dll**
- On Windows the unit detects the system automatically once `jemalloc4p.pas` is included in the project.
- **Note: the Windows prebuilt libraries require the vcruntime runtime (VS2022).**

### Linux: build it yourself before use

- The Linux build adapts to the system automatically; it takes about two minutes on a Raspberry Pi 4.
- After building, copy **libjemalloc.so** into your project directory.
  - Check the exported symbols with `nm ./libjemalloc.so`; different environments change the exported symbols of the build.
  - Build the project after adding `jemalloc4p.pas`; if you get errors such as `undefined reference to xxx`, adjust the exported symbols.
- If **ZServer4D** runs on Linux under FPC, attaching jemalloc4p removes the slow send/receive speed problem.
- When using **ZServer4D** to develop IoT boards, jemalloc4p is an essential library; no further explanation needed.
- On a bare Ubuntu-like system, install the prerequisites first: `sudo apt-get install autoconf automake libtool`
- Debian can build and install directly.

```batch
git clone https://github.com/jemalloc/jemalloc
cd jemalloc
./autoconf
./configure
make -j4
sudo make install PREFIX=/usr/lib
```

### OSX and IOS: build it yourself before use

- For an iOS static library, build it yourself and copy `libjemalloc.a` into the Delphi project for linking.
- For an OSX dynamic library, copy `libjemalloc.dylib` into the Delphi project so it is bundled with the package.

```batch
$ git clone https://github.com/jemalloc/jemalloc
$ cd jemalloc
$ ./autoconf
$ ./configure
$ make -j2
$ make install
```

# Update notes

**2024-12** All DLLs are now built with VS2022 uniformly, and the dependency libraries have been updated accordingly.

---

by.qq600585

2021-6

---

## Project dependencies

- This repository is a standalone project and declares no mandatory dependency on other repositories in the family; toolchains, third-party components, models and other requirements for building and running are described in the appropriate sections above.

---

## Technology Systems

Classified by source files:

- Foundation library (S01)

---

## Code Statistics

- Code lines (non-empty, non-comment): 572
- Physical lines: 861
- Code files: 6
- Language breakdown: C/C++ 302 (52.8%); Pascal 270 (47.2%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and, based on statistical estimates, an average of 3 or more failed attempts per project; here we conservatively assume 3 failures (1 success + 3 failed retries = 4 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.
>
> No project is conjured out of thin air: every project is built through repeated failures, setbacks, and retries, which is the normal way an AI agent develops software. Before agents and the AI era became mainstream, the author also frequently overturned his own designs and architectures; each overturn was a step forward, and each overturn meant starting over from scratch. Traces of this evolution can be seen in projects such as ZServer4D and in the path from ZNet to ZNetV2.

- Source size: about 7,392 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 147,840 input tokens, about 59,136 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥2.93（$0.41）
- Claude (Claude Sonnet 5.5/5.6): about ¥6.30（$0.89）
- GPT (GPT-6.2 Sol): about ¥6.30（$0.89）

---

## Licensing and legal risk self-assessment checklist

> This checklist is an engineering self-assessment. It is not legal advice and does not warrant clean title; read the root `LICENSE`, `THIRD_PARTY_NOTICES.md` and `LICENSES/` before use or distribution.

- **Root license**: MIT (see the root `LICENSE`); third-party components (if any) retain their own licenses.
- **Source redistribution**: keep the root `LICENSE`, copyright notices, source-file headers and third-party license notices; when modifying third-party files, keep the original notices and state the changes.
- **Binary and model distribution**: ship this repository's license and third-party notices with the package; if Release assets contain third-party libraries or models, attach their full license texts and attribution as required upstream.
- **Commercial / closed-source distribution**: you may use the original parts after retaining the copyright and license notices; if GPL/LGPL/proprietary third-party files are included, check their obligations item by item and replace them or obtain a license first.
- **Patents and standards**: where codecs, algorithms, models or industry standards are involved, the repository license grants no patent license; perform your own FTO / patent assessment before commercial distribution.
- **No warranty**: the software is provided "as is", without warranties of merchantability, fitness for a particular purpose or non-infringement; use at your own risk.
- **Conclusion**: if you cannot accept any residual risk above, replace the relevant components, obtain a license, or stop using or distributing the project.

## About the author

**Lao Zhang (QQ: 600585)** — independent developer (PassByYou888), long-time maintainer of the Z-series open-source projects. Projects and feedback: <https://github.com/PassByYou888>.
