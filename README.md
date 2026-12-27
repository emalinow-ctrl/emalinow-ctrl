# jns (`emalinow-ctrl`)

Systems & performance engineer building low-overhead desktop tools in **.NET 11 / C# 15 (NativeAOT)**, **Win32 / Direct2D**, and **Rust**.

No Electron, no WebView2 wrappers, no speculative registry tweaks—just direct OS APIs, measured benchmarks, and atomic rollback.

### Featured Project

- **[strata](https://github.com/emalinow-ctrl/strata)** — Zero-Electron `.NET 11` NativeAOT Windows 11 hybrid-core & I/O governor, Diagnostics-Performance boot profiler (Event IDs 100–103), parallel `FindFirstFileExW (LARGE_FETCH)` directory scanner, and evidence-based optimizer with SHA-256-verified Zstandard (`.strata.zst`) rollback snapshots and a hardware-accelerated **Direct2D 1.1 + DirectWrite** live HUD.
  - **9.7 MB** standalone NativeAOT binary (`linux-x64`), **4.92 ms** median cold start
  - Built-in `.NET 11` `ZstandardStream` **1.43× faster** with **4× fewer managed allocations** and **4.1% vs 11.6%** raw size compared to `GZipStream`
  - Green CI across `linux-x64`, `win-x64`, and `win-arm64` NativeAOT

### Open-Source Contributions

- **`dotnet/runtime`** — Single-pass UTF-16 to UTF-8 encoding (`Ascii.FromUtf16` + `Utf8.FromUtf16`) for `System.Formats.Cbor.CborWriter.WriteTextString` targeting [`dotnet/runtime#139333`](https://github.com/dotnet/runtime/issues/139333) ([branch `cbor-writetextstring-single-pass`](https://github.com/emalinow-ctrl/runtime/tree/cbor-writetextstring-single-pass)).
  - **1.85× faster** short ASCII keys (`18.05 ns → 9.76 ns`), **1.21× faster** 10-field CBOR object maps (`417.64 ns → 346.40 ns`), **1.27× faster** non-ASCII strings without header shift, **2,688 / 2,688** tests passing
- **`OpenMouse-Project/Desktop` & `keyboard-protocol`** — Logitech composite HID receiver fixes, onboard DPI stage writes, and PRO X TKL keyboard protocol support.

### Stack

`.NET 11` · `C# 15` · `NativeAOT` · `Win32 / NTDLL / Direct2D 1.1` · `BenchmarkDotNet` · `Rust` · `TypeScript`

---

Open to **Systems, .NET Runtime/Performance, and Windows Engineering** roles — feel free to reach out via GitHub.
