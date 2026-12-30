# jns (`emalinow-ctrl`)

I build Windows and .NET systems software — mostly C# on .NET 11 NativeAOT, Win32 / Cloud Files interop, and the occasional kernel minifilter when Windows gets in the way. I also write Rust and TypeScript.

Certified ABSA 4th Class Power Engineer.

### What I'm working on

**[Hydrant](https://github.com/emalinow-ctrl/hydrant)** (`v0.9.0`) — a NativeAOT `.NET 11` Cloud Files API (`cfapi`) provider that lets you open huge remote files (HTTP, HuggingFace, Google Drive, S3/R2, remote ZIP/TAR, and post-quantum `.hpq`) as normal Windows files and only download the exact byte ranges you touch.

- Zero external NuGet packages in `src/`. Uses a custom keep-alive HTTP/1.1 streaming cursor (`RawHttpRangeClient`) alongside multiplexed HTTP/2 & HTTP/3 (QUIC), format-aware prefetching for 4K video scrubbing and Safetensors/Parquet headers, and a sparse NVMe cache with FastCDC deduplication.
- Consistently ahead of `rclone mount` on Windows 11 in cold/warm random reads, 4K cloud video TTFF/scrubbing, RAM (`~24–33 MB`), and CPU — with every benchmark run SHA-256 verified.
- Includes an experimental Filter Manager minifilter (`drivers/hydrantflt`, altitude `370050`) to work around a `cldflt.sys` partial-MDL alignment bug (`Win32 327`), plus CI that checks 78 struct layouts directly against the Windows SDK `<cfapi.h>` header.

**[didithelp](https://github.com/emalinow-ctrl/didithelp)** — record a game before and after a tweak so you can actually tell if the change helped.

### Open-source work

- **SciSharp/LLamaSharp**: ARM64 Vulkan build & loader fixes for Windows and Linux ([PR #1531](https://github.com/SciSharp/LLamaSharp/pull/1531), [PR #1532](https://github.com/SciSharp/LLamaSharp/pull/1532), [PR #1533](https://github.com/SciSharp/LLamaSharp/pull/1533)).
- **dotnet/runtime**: Single-pass UTF-16 to UTF-8 encoding in `CborWriter.WriteTextString` ([PR #139925](https://github.com/dotnet/runtime/pull/139925), ~1.85x faster on short ASCII keys).
- **OpenMouse-Project**: Logitech PRO X TKL support ([keyboard-protocol #66](https://github.com/OpenMouse-Project/keyboard-protocol/pull/66), merged) plus onboard DPI and PRO X TKL support in Desktop ([#229](https://github.com/OpenMouse-Project/Desktop/pull/229), [#231](https://github.com/OpenMouse-Project/Desktop/pull/231)).
- **MicrosoftDocs/sdk-api** & **CsWin32**: `cfapi.h` `ParamSize` / `CF_SIZE_OF_OP_PARAM` and `cldflt.sys` docs ([sdk-api #2294](https://github.com/MicrosoftDocs/sdk-api/pull/2294), [CsWin32 #1903](https://github.com/microsoft/CsWin32/issues/1903)).
- **microsoft/winget-pkgs**: Hydrant `0.9.0` portable `win-x64` package ([PR #520395](https://github.com/microsoft/winget-pkgs/pull/520395)).

### Tools & stack

`C#` · `.NET 11` · `NativeAOT` · `Win32` · `WDM / Filter Manager (WDK)` · `Direct2D` · `BenchmarkDotNet` · `Rust` · `TypeScript`

---

Open to junior and intermediate .NET, Windows, and systems roles (remote or New York). Feel free to reach out on GitHub.