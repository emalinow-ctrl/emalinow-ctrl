# jns (`emalinow-ctrl`)

C# and .NET developer who works close to Windows: **NativeAOT**, **Win32 and Cloud Files interop**, and concurrency that holds up under cancellation. I also write Rust and TypeScript.

### Featured project

**[Hydrant](https://github.com/emalinow-ctrl/hydrant)**: a NativeAOT .NET 11 provider for the Windows Cloud Files API (`cfapi`) that hydrates exact byte ranges on demand.

- Follows the `cldflt.sys` 4 KB and end-of-file alignment rules on every transfer, failures included.
- Handles a `CANCEL_FETCH_DATA` that covers only part of a fetch, so one reader cancelling doesn't cut off the bytes other readers still need.
- No reflection and no NuGet dependencies in `src/`: `LibraryImport`, `UnmanagedCallersOnly` callbacks and source-generated JSON.
- CI checks the struct layouts byte for byte against the real Windows SDK headers, and runs a 64-reader mock torture test.

### Open-source contributions

- **OpenMouse-Project/keyboard-protocol**: [PR #66](https://github.com/OpenMouse-Project/keyboard-protocol/pull/66), merged. Logitech PRO X TKL support, tested on the real keyboard: report rate, onboard profiles and a battery-reading fix.
- **dotnet/runtime**: [PR #139925](https://github.com/dotnet/runtime/pull/139925), in review. Single-pass UTF-16 to UTF-8 encoding in `CborWriter.WriteTextString`, 1.85x faster on short ASCII keys in my BenchmarkDotNet runs.
- **OpenMouse-Project/Desktop**: [PR #229](https://github.com/OpenMouse-Project/Desktop/pull/229) (onboard DPI writes) and [PR #231](https://github.com/OpenMouse-Project/Desktop/pull/231) (PRO X TKL support), in review.

### Stack

`C#` · `.NET 11` · `NativeAOT` · `Win32` · `Direct2D` · `BenchmarkDotNet` · `Rust` · `TypeScript`

---

Open to junior and intermediate .NET, Windows and systems roles. <!-- PLACEHOLDER: where you can work, e.g. "Based in <city>; open to remote." --> Reach out through GitHub.
