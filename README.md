<div align="center">

# jns (`emalinow-ctrl`)

**Windows & .NET Systems Developer** · Certified ABSA 4th Class Power Engineer

`C#` · `.NET 11` · `NativeAOT` · `Win32 / cfapi` · `WDK Minifilters` · `Rust` · `TypeScript`

</div>

---

I build Windows and .NET systems software close to the OS: NativeAOT services, Win32 and Cloud Files API interop, concurrency under cancellation, and the occasional kernel minifilter when Windows gets in the way.

### Projects

#### [Hydrant](https://github.com/emalinow-ctrl/hydrant) (`v0.9.0`)
NativeAOT `.NET 11` Cloud Files API (`cfapi`) provider that mounts remote files (HTTP, HuggingFace, Google Drive, S3/R2, remote ZIP/TAR, and post-quantum `.hpq`) as native Windows placeholders and hydrates only the exact byte ranges read.

- **Zero external NuGet dependencies in `src/`:** custom keep-alive HTTP/1.1 streaming cursors (`RawHttpRangeClient`), multiplexed HTTP/2 & HTTP/3 (QUIC), format-aware prefetching (4K video `moov`/GOP, Safetensors, Parquet), and a sparse NVMe cache with FastCDC deduplication.
- **Verified performance on Windows 11:** ahead of `rclone mount` in cold/warm random reads, 4K cloud video TTFF and scrubbing, RAM (`~24–33 MB`), and CPU, with every benchmark run SHA-256 verified.
- **Kernel & ABI rigor:** includes an experimental Filter Manager minifilter (`drivers/hydrantflt`, altitude `370050`) working around a `cldflt.sys` partial-MDL alignment bug (`Win32 327`), plus CI verifying 78 struct layouts directly against `<cfapi.h>`.

#### [didithelp](https://github.com/emalinow-ctrl/didithelp)
Record a game before and after a tweak so you can measure whether the change actually helped.

---

### Open-Source Contributions

| Repository | Contribution | Status |
|---|---|---|
| **[OpenMouse-Project/keyboard-protocol](https://github.com/OpenMouse-Project/keyboard-protocol/pull/66)** | Logitech PRO X TKL support (report rate, onboard profiles, battery-reading fix) | Merged |
| **[SciSharp/LLamaSharp](https://github.com/SciSharp/LLamaSharp/pull/1531)** | ARM64 Vulkan build, loader, and packaging fixes for Windows & Linux ([#1531](https://github.com/SciSharp/LLamaSharp/pull/1531), [#1532](https://github.com/SciSharp/LLamaSharp/pull/1532), [#1533](https://github.com/SciSharp/LLamaSharp/pull/1533)) | Open |
| **[dotnet/runtime](https://github.com/dotnet/runtime/pull/139925)** | Single-pass UTF-16 to UTF-8 encoding in `CborWriter.WriteTextString` (~1.85× faster on short ASCII keys) | Open |
| **[microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs/pull/520395)** | `emalinow-ctrl.Hydrant` `0.9.0` portable `win-x64` package manifest | Open |
| **[MicrosoftDocs/sdk-api](https://github.com/MicrosoftDocs/sdk-api/pull/2294)** | `cfapi.h` `ParamSize` (`CF_SIZE_OF_OP_PARAM`), validation flags, and `cldflt.sys` alignment notes | Open |
| **[microsoft/CsWin32](https://github.com/microsoft/CsWin32/issues/1903)** | Proposal for `CF_SIZE_OF_OP_PARAM` and `CF_CALLBACK_REGISTRATION_END` projection helpers | Open |
| **[OpenMouse-Project/Desktop](https://github.com/OpenMouse-Project/Desktop/pull/229)** | Onboard DPI writes ([#229](https://github.com/OpenMouse-Project/Desktop/pull/229)) and Logitech PRO X TKL support ([#231](https://github.com/OpenMouse-Project/Desktop/pull/231)) | Open |

---

### Stack

| Area | Technologies |
|---|---|
| **Systems & Runtime** | C#, .NET 11, NativeAOT, BenchmarkDotNet, Rust |
| **Windows & Kernel** | Win32, Cloud Files API (`cfapi` / `cldflt.sys`), WDM / Filter Manager (WDK), Direct2D |
| **Web & Tooling** | TypeScript, PowerShell 7, GitHub Actions |

---

<div align="center">

*Open to junior and intermediate .NET, Windows, and systems roles (remote or New York). Feel free to reach out on GitHub.*

</div>