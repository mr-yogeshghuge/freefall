# Freefall for Windows

This repository builds the original Freefall project for Windows without redesigning it. The upstream source is included as a Git submodule at `upstream-freefall`, preserving its UI, prompts, agent logic, safety rules, and shared code. Any Windows-specific fixes will be kept small and reviewable.

## Windows 11 guide

See [docs/WINDOWS-11.md](docs/WINDOWS-11.md) for the Windows 11 x64 prerequisites, setup, build, verification, safety notes, and current limitations.

## Get the source

```powershell
git clone --recurse-submodules https://github.com/mr-yogeshghuge/freefall.git
cd freefall
```

If already cloned: `git submodule update --init --recursive`.

## Build the Windows MSI

Requirements: x64 Windows, Visual Studio Build Tools with C++ workload, Rust toolchain 1.98.1 with the MSVC target, PowerShell 7, Python 3.13.17 host Python, and WiX Toolset 5.0.2.

```powershell
Set-Location upstream-freefall
pwsh clients/windows/packaging/build-msi.ps1 -HostPython python -Version 0.3.1
```

The MSI is written to `upstream-freefall/clients/windows/packaging/out/Freefall-0.3.1-x64.msi`.

## Known upstream limitations

The upstream Windows client is marked preview. Its Windows documentation says drive mode is not yet available through the headless client, and real-desktop end-to-end testing has not yet been completed. We will not claim full feature parity until these gaps are tested and resolved.

## Project rules

- Preserve upstream behavior and visual design; change only what Windows requires.
- Keep the upstream source pinned to a reviewed commit.
- Never commit API keys, provider tokens, credentials, screen captures, or other secrets.
- Keep experimental changes off `main` until automated checks and Windows testing pass.

## License

The upstream project is MIT-licensed. See `upstream-freefall/LICENSE` after initializing the submodule. Preserve the upstream copyright and license notice with redistributed substantial portions.
