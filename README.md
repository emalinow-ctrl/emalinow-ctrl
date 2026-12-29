# jns (`emalinow-ctrl`)

C# and .NET developer who works close to Windows: **NativeAOT**, **Win32 and Cloud Files interop**, **Windows File System Minifilters (WDK)**, and concurrency that holds up under cancellation. I also write Rust and TypeScript.

Certified ABSA 4th Class Power Engineer.

### Featured project

**[Hydrant](https://github.com/emalinow-ctrl/hydrant)** (`v0.8.0`): a NativeAOT `.NET 11` provider for the Windows Cloud Files API (`cfapi`) that hydrates exact byte ranges on demand.

- **Faster than `rclone mount` on Windows 11:** `1,515 MB/s` sequential, `621 MB/s` warm random, `66 MB/s` cold random, and `77 ms` mount ready (`bytes_ok: true`, `0.656 ms` P50 inside Hydrant) using a zero-alloc keep-alive `Socket` HTTP/1.1 range client with 6-stream parallel POH read-ahead and zero external NuGet dependencies in `src/`.
- Follows the `cldflt.sys` 4 KB and end-of-file alignment rules on every transfer, failures included, and handles partial `CANCEL_FETCH_DATA` without starving sibling readers.
- Includes an experimental, security-hardened **Windows File System Minifilter** (`drivers/hydrantflt/hydrantflt.c`, altitude `370050` above `CldFlt`) that eliminates Microsoft `cldflt.sys` Win32 Error `327`/`379` on persistent partial placeholders (`200/200` odd-offset sync and overlapped reads byte-exact).
- CI checks 78 struct layouts byte-for-byte against the real Windows SDK `<cfapi.h>` header and runs a 64-reader torture suite on every push.

### Open-source contributions

- **OpenMouse-Project/keyboard-protocol**: [PR #66](https://github.com/OpenMouse-Project/keyboard-protocol/pull/66), merged. Logitech PRO X TKL support, tested on the real keyboard: report rate, onboard profiles and a battery-reading fix.
- **dotnet/runtime**: [PR #139925](https://github.com/dotnet/runtime/pull/139925), in review. Single-pass UTF-16 to UTF-8 encoding in `CborWriter.WriteTextString`, 1.85x faster on short ASCII keys in my BenchmarkDotNet runs.
- **microsoft/winget-pkgs**: [PR #520395](https://github.com/microsoft/winget-pkgs/pull/520395), validation passed. Adds `emalinow-ctrl.Hydrant` `0.8.0` portable `win-x64` manifest.
- **MicrosoftDocs/sdk-api**: [PR #2294](https://github.com/MicrosoftDocs/sdk-api/pull/2294), in review. Documents `CF_OPERATION_PARAMETERS.ParamSize` (`CF_SIZE_OF_OP_PARAM`), fixes `CF_HYDRATION_POLICY_MODIFIER_VALIDATION_REQUIRED`, and notes `cldflt.sys` unaligned read behavior.
- **microsoft/CsWin32**: [Issue #1903](https://github.com/microsoft/CsWin32/issues/1903). Proposal for `cfapi.h` `CF_SIZE_OF_OP_PARAM` and `CF_CALLBACK_REGISTRATION_END` projection helpers.
- **OpenMouse-Project/Desktop**: [PR #229](https://github.com/OpenMouse-Project/Desktop/pull/229) (onboard DPI writes) and [PR #231](https://github.com/OpenMouse-Project/Desktop/pull/231) (PRO X TKL support), in review.

### Stack

`C#` · `.NET 11` · `NativeAOT` · `Win32` · `WDM / Filter Manager (WDK)` · `Direct2D` · `BenchmarkDotNet` · `Rust` · `TypeScript`

---

Open to junior and intermediate .NET, Windows and systems roles, remote or in New York. Reach out through GitHub.