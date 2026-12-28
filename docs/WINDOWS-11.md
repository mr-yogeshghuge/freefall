# Windows 11 Installation and Build Guide

This guide covers the Windows 11 x64 preview of the original Freefall project. The upstream Windows client is still marked preview; this guide does not claim feature parity with macOS.

## 1. What you need

- Windows 11, 64-bit (x64).
- Internet access for the initial toolchain and source downloads.
- Visual Studio 2022 Build Tools with the **Desktop development with C++** workload, including the MSVC compiler and Windows 10/11 SDK.
- Git for Windows.
- PowerShell 7.
- Python 3.13.17 (64-bit).
- Rust 1.98.1 with the MSVC target.
- WiX Toolset 5.0.2.

Use official vendor download pages for these tools. Do not download installers from unofficial mirrors.

## 2. Get the project and upstream source

Open PowerShell 7 and run:

```powershell
git clone --recurse-submodules https://github.com/mr-yogeshghuge/freefall.git
Set-Location freefall
git switch windows-port
git submodule update --init --recursive
```

The upstream Freefall source is pinned as a submodule in `upstream-freefall`. Keeping it pinned makes the source revision explicit and avoids silently changing the upstream code.

## 3. Check the toolchain

```powershell
git --version
pwsh --version
python --version
rustc --version
cargo --version
```

Confirm the Rust MSVC target is installed:

```powershell
rustup target add x86_64-pc-windows-msvc --toolchain 1.98.1
```

If the C++ compiler is not found, open the **x64 Native Tools Command Prompt for VS 2022** or install the missing C++ workload and Windows SDK.

## 4. Build the MSI

From the repository root:

```powershell
Set-Location upstream-freefall
pwsh clients/windows/packaging/build-msi.ps1 -HostPython python -Version 0.3.1
```

Expected output:

```text
clients/windows/packaging/out/Freefall-0.3.1-x64.msi
```

The build may fail if the pinned toolchain or packaging prerequisites are missing. Read the first error from the build log rather than repeatedly rerunning the command.

## 5. Verify the installer

Before installation, calculate the MSI hash:

```powershell
Get-FileHash .\clients\windows\packaging\out\Freefall-0.3.1-x64.msi -Algorithm SHA256
```

Compare it with the checksum published for the exact release artifact, if one is provided. A locally built MSI will not necessarily match the upstream release checksum.

Install and smoke-test using the upstream script:

```powershell
$msi = Get-ChildItem .\clients\windows\packaging\out -Filter "Freefall-*-x64.msi" | Select-Object -First 1
pwsh .\clients\windows\packaging\check-msi.ps1 -Msi $msi.FullName
```

Do not bypass Windows security warnings for an artifact whose origin or hash you cannot verify. The upstream Windows MSI is currently unsigned, so Windows SmartScreen may show a warning.

## 6. First run and safe usage

- Start with the upstream Demo / fake mode where possible; it is intended for a dry-run and does not operate your real desktop.
- Read the consent screen carefully. Screen and voice data may be sent to the AI provider you select.
- Grant only the Windows permissions the app actually requests and only after reviewing the purpose.
- Keep real desktop control disabled until you understand the mode and its safety implications.
- Use the app's emergency stop behavior and never test automation on accounts or files where an accidental action could cause harm.
- Never put API keys, provider tokens, credentials, screenshots, or personal data in Git commits or issue reports.

## 7. Current limitations

The upstream README identifies Windows as a preview. In particular, drive mode is not yet available through the headless Windows client, and full end-to-end testing on real Windows desktops has not been completed. An MSI build or an install/uninstall smoke test alone does not prove full feature parity.

## 8. Troubleshooting

**Rust or linker errors:** verify Visual Studio Build Tools, the C++ workload, Windows SDK, and the `x86_64-pc-windows-msvc` target.

**Python not found:** install 64-bit Python 3.13.17 and ensure the Python launcher or `python` is available in a new PowerShell session.

**Submodule directory is empty:** run `git submodule update --init --recursive` from the repository root.

**MSI not produced:** inspect the complete output from `build-msi.ps1`; confirm the tool versions and that the build is running from `upstream-freefall`.

## Scope and status

This repository currently references the original upstream source as a pinned Git submodule. It is not yet a byte-for-byte vendored copy of every upstream file. The Windows workflow builds from that pinned source and tests installation on a GitHub-hosted Windows runner. A successful workflow run and real-device Windows 11 testing are still required before calling the installer production-ready.
