# jns (`emalinow-ctrl`)

Windows and .NET developer. Mostly C# on .NET 11 NativeAOT, Win32 and Cloud Files interop, and the occasional kernel minifilter when Windows gets in the way. I also write Rust and TypeScript.

Certified ABSA 4th Class Power Engineer.

### Projects

- **[Hydrant](https://github.com/emalinow-ctrl/hydrant)** (`v0.9.0`): a single-file NativeAOT `.NET 11` provider for the Windows Cloud Files API (`cfapi`). Mounts HTTP, HuggingFace, Google Drive, S3/R2, remote ZIP/TAR, and post-quantum `.hpq` files as normal Windows folders and downloads only the byte ranges you read. Zero external NuGet dependencies in `src/`, faster than `rclone mount` on Windows 11 in random reads, 4K video scrubbing, RAM, and CPU, with an experimental Filter Manager minifilter (`drivers/hydrantflt`) for a `cldflt.sys` alignment bug (`Win32 327`).
- **[didithelp](https://github.com/emalinow-ctrl/didithelp)**: record a game before and after a tweak so you can actually tell whether the change helped.

### Open-source contributions

- **SciSharp/LLamaSharp**: ARM64 Vulkan build and loader fixes for Windows and Linux ([#1531](https://github.com/SciSharp/LLamaSharp/pull/1531), [#1532](https://github.com/SciSharp/LLamaSharp/pull/1532), [#1533](https://github.com/SciSharp/LLamaSharp/pull/1533)).
- **dotnet/runtime**: single-pass UTF-16 to UTF-8 encoding in `CborWriter.WriteTextString` ([#139925](https://github.com/dotnet/runtime/pull/139925), ~1.85x faster on short ASCII keys).
- **OpenMouse-Project**: Logitech PRO X TKL support ([keyboard-protocol #66](https://github.com/OpenMouse-Project/keyboard-protocol/pull/66), merged), plus onboard DPI writes and PRO X TKL support in Desktop ([#229](https://github.com/OpenMouse-Project/Desktop/pull/229), [#231](https://github.com/OpenMouse-Project/Desktop/pull/231)).
- **MicrosoftDocs/sdk-api** & **CsWin32**: `cfapi.h` `ParamSize` / `CF_SIZE_OF_OP_PARAM` and `cldflt.sys` docs ([sdk-api #2294](https://github.com/MicrosoftDocs/sdk-api/pull/2294), [CsWin32 #1903](https://github.com/microsoft/CsWin32/issues/1903)).
- **microsoft/winget-pkgs**: Hydrant `0.9.0` portable `win-x64` manifest ([#520395](https://github.com/microsoft/winget-pkgs/pull/520395)).

### Stack

`C#` · `.NET 11` · `NativeAOT` · `Win32` · `WDM / Filter Manager (WDK)` · `Direct2D` · `BenchmarkDotNet` · `Rust` · `TypeScript`

---

Open to junior and intermediate .NET, Windows, and systems roles (remote or New York). Reach out on GitHub.