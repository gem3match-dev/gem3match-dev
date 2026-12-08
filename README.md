### Hi, I'm Gem3Match Dev

I build small, self-contained tools that keep working after the service behind them shuts down — no accounts, no servers, no telemetry.

**Things I've made** (all MIT licensed, all single-file where possible):
- **[SIGNAL LUTs — 19 measured film looks](https://gem3match-dev.github.io/signal-luts/)** — plus a [free browser previewer](https://gem3match-dev.github.io/signal-luts/try/) where you drop your own photo and 19 grades are applied on the spot, no upload and no account. Every look was checked for two things a 3D cube view hides: whether it shifts a 50% neutral grey, and where it clips. My first version clipped 22% of the frame at full strength while the cube looked perfectly smooth; replacing the hard clip at 1.0 with an exponential roll-off got that to zero.

- **[PE Inspector](https://gem3matchdev.itch.io/pe-doctor-pro)** — one window that tells you what a Windows executable is made of: sections, imports, exports, strings, signature, hardening flags, version info. The part that earns its place: it measures decodable instruction coverage alongside entropy, because **entropy cannot move under XOR**. Measured on version.dll's .text section (12,288 bytes):

  | case | entropy | decodable |
  |---|---|---|
  | original | 5.4067 | 100.00% |
  | xor 0x5A | 5.4067 | 2.54% |
  | xor 0xFF | 5.4067 | 0.69% |
  | xor 0x01 | 5.4067 | 0.13% |

  Four files, identical entropy to four decimal places. One column separates them. I ran the same files through entropystrip 1.3.0 and packerscope 0.4.0 first — both report the obfuscated files as clean, with numbers identical to the unmodified file. A free 30 MB build reads the first 3 sections; the full one reads everything.

- **[pe-obfuscation-detection](https://github.com/gem3match-dev/pe-obfuscation-detection)** — the measurement above as a library, plus the key recovery. Try all 255 single-byte keys, keep the one whose output decodes: the winner hits 100.00% while the runner-up sits at 5.70%, a 94.30 percentage-point gap. Nothing to tune.

- **[speech-denoise](https://gem3match-dev.github.io/speech-denoise/)** — strip hum, fan noise and hiss from a recording, or push a whole podcast episode to −16 LUFS / −1.5 dBTP in one command. `--report` is free and unlimited: it prints the SNR table for *your* recording, including the cases where the tool makes speech harder to follow. The licence ($9) covers writing the cleaned file. Measured on 30 s of real speech from The Changelog, five noise types at two levels: mains hum drops 9–12 dB with speech untouched, hiss and fan 4–6 dB, and keyboard clicks are the honest weak spot — a click looks like a speech onset to a spectral-subtraction filter, so part of the consonant goes with it.

- **[Chinese NPC voice pack](https://gem3match-dev.github.io/store/)** — 560 Mandarin lines, five characters, six situations each, 17.6 minutes. Written for wuxia and xianxia settings rather than translated from English: 列阵，别让他们冲进来 (hold the line), 留下买路钱 (toll). Every line was transcribed back with Whisper and scored — 405 of 560 came back exact, mean character error 0.0511, and the 29 worst were regenerated. One complete character is free.

- **[VAT invoice generator](https://gem3match-dev.github.io/vat-invoice-generator/)** — paste an AliExpress, Temu or Amazon order and get an A4 VAT invoice. Nine amount conventions, size rows ignored, runs offline. It prints what the receipt says and does not verify the numbers against any registry.

- **[PDF Template Generator](https://gem3match-dev.github.io/match3-canvas-engine/generator.html)** — fill a form, get a print-ready A4 PDF. Exact millimetre geometry (794 × 1123 px at 96 dpi = 210 × 297 mm), runs offline in the browser, client data never leaves the machine.

- **[Match3 Canvas Engine](https://github.com/gem3match-dev/match3-canvas-engine)** — a hand-written 2D match-3 engine. Pure Canvas 2D, zero dependencies, zero image assets, 1,430 lines, 61 automated tests passing.

- **[English listening practice](https://gem3match-dev.github.io/free-english-listening-practice/)** — 30 conversations, 60 audio files, 150 questions, 150 gap fills, 180 vocabulary items, 42-page workbook. Ten conversations are free.

All eight are on **[one page](https://gem3match-dev.github.io/store/)** with the price and where the free part stops.

**Currently contributing to [RustChain](https://github.com/Scottcjn/Rustchain)** — a Layer-1 that runs on proof-of-antiquity: nodes are scored by the age of their silicon rather than raw hashrate, so a 2008 PowerPC box is worth more to the network than a 2024 server. It is the only chain I've seen where the incentive to keep old hardware alive and the incentive to secure the network point the same direction.

I check things rather than assume them — before writing about their node I read the health endpoint directly, and before trusting a payout claim I read the ledger. Small, well-scoped, verifiable work over grand promises.

---

<sub>Tools: TypeScript · Python · Canvas 2D · Capstone · pefile · Playwright · FFmpeg</sub>
