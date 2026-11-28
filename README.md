# Guillotine for Baldur’s Gate 3 — Nexus review source

**Nexus mod:** [Guillotine, mod 27015](https://www.nexusmods.com/baldursgate3/mods/27015)

**Reviewed file:** Version 2, `Guillotine-Nexus.rar`, 134,374,689 bytes.

**Download:** [Audit source and build files](Guillotine-Review-Source.zip) (SHA-256 `0467efed0576473d8179273d1a76dddbcf6112ed96ba360d681f434cdc9d1e73`).

Extract the source ZIP. Its README contains the exact build inputs, commands, upstream links and the version 2 binary inventory. The source includes the C# launcher, the C# model pool worker, the local LSLib patch and the distributed Python, Lua and PowerShell code.

## Rebuild the launcher and model worker

Requires Windows with the .NET Framework C# compiler at `%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe`, PowerShell 7 and an extracted copy of version 2. The script uses the extracted converter and .NET 8.0.33 assemblies as build references. Output goes into this source folder’s `build` directory by default.

```powershell
pwsh -NoProfile -File .\Build-Review.ps1 -ReleaseDirectory 'C:\Review\Guillotine-Nexus'
```

This produces `GuillotineLauncher.exe` and `HTDModelPool.dll`. The launcher is named `头颅工坊.exe` in the submitted distribution. Compiler metadata can make rebuilt hashes differ from the submitted binaries.

Both components rebuilt successfully from this source. The rebuilt launcher passed its `--verify` layout check.

## Reproduce the converter patch

1. Download [ExportTool-v1.20.4.zip](https://github.com/Norbyte/lslib/releases/download/v1.20.4/ExportTool-v1.20.4.zip) and extract `Packed/LSLib.dll`.
2. Obtain [Mono.Cecil 0.11.6](https://www.nuget.org/packages/Mono.Cecil/0.11.6) and extract `lib/netstandard2.0/Mono.Cecil.dll`.
3. Run the following command with your extracted file paths.

```powershell
pwsh -NoProfile -File .\Build-Review.ps1 `
  -ReleaseDirectory 'C:\Review\Guillotine-Nexus' `
  -OriginalLSLib 'C:\Review\ExportTool\Packed\LSLib.dll' `
  -MonoCecil 'C:\Review\Cecil\lib\netstandard2.0\Mono.Cecil.dll'
```

The patch validates the original assembly hash and changes `GLTFMeshBuildWrapper.Build` to preserve the vertex indices returned by SharpGLTF. Applying it to the official v1.20.4 assembly reproduced the exact `LSLib.dll` shipped in version 2. This behavior is based on [LSLib PR 304](https://github.com/Norbyte/lslib/pull/304).

## Build a sample BG3 mod package

From the extracted version 2 folder, use your existing BG3 installation and a fresh output directory. This command builds a sample PAK on disk. The GUI has a separate installation step.

```powershell
Set-Content -LiteralPath .\review-selection.json -Encoding ascii -Value '{"keys":["gortash"],"requestedKeys":["gortash"]}'
& .\runtime\python\python.exe -I -B -X utf8 .\work\scripts\run_direct_local_builder.py `
  --game 'C:\Games\Baldurs Gate 3' --selection .\review-selection.json --output .\review-output
```

The sample build requires the recipe data from the extracted release and original assets from an installed copy of Baldur’s Gate 3.
