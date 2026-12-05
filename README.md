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

- **[PDF Template Generator](https://gem3match-dev.github.io/match3-canvas-engine/generator.html)** — fill a form, get a print-ready A4 PDF. Exact millimetre geometry (794 × 1123 px at 96 dpi = 210 × 297 mm), runs offline in the browser, client data never leaves the machine.

- **[Match3 Canvas Engine](https://github.com/gem3match-dev/match3-canvas-engine)** — a hand-written 2D match-3 engine. Pure Canvas 2D, zero dependencies, zero image assets, 1,430 lines, 61 automated tests passing.

**Currently contributing to [RustChain](https://github.com/Scottcjn/Rustchain)** — a Layer-1 that runs on proof-of-antiquity: nodes are scored by the age of their silicon rather than raw hashrate, so a 2008 PowerPC box is worth more to the network than a 2024 server. It is the only chain I've seen where the incentive to keep old hardware alive and the incentive to secure the network point the same direction.

I check things rather than assume them — before writing about their node I read the health endpoint directly, and before trusting a payout claim I read the ledger. Small, well-scoped, verifiable work over grand promises.

---

<sub>Tools: TypeScript · Python · Canvas 2D · Capstone · pefile · Playwright · FFmpeg</sub>
