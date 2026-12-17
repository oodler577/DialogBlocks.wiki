# Building from source

**Starter page for contributors.** The current maintenance scripts reproduce the legacy native build, not the planned modern CMake/SDK installer. A binary user does not generally need to build DialogBlocks.

Clone the repository and check out the intended branch or exact release commit. Keep the historical archive tag untouched.

```sh
git clone https://github.com/oodler577/DialogBlocks.git
cd DialogBlocks
git branch -a
```

Read the [source README](https://github.com/oodler577/DialogBlocks/blob/main/README.md) and [maintenance workflow](https://github.com/oodler577/DialogBlocks/blob/maintenance/5.22/.github/workflows/dialogblocks-522.yml) for the pinned build procedure.

## Windows

The maintained legacy recipe uses Windows x86 Visual Studio 2022 C++ tooling, the supplied modified wxWidgets 2.8.12 source, Python, and Inno Setup 6. The CI entry point is `ci/windows.ps1`; it builds and stages the app, validates the executable metadata, packages ZIP and Setup, and runs tests. Follow the workflow prerequisites rather than mixing independently built toolkit binaries.

```powershell
.\ci\windows.ps1 -Output C:\db-build-output
```

## Linux

The legacy workflow uses Ubuntu 24.04, GCC 12 and GTK2 development libraries, Python, Xvfb and related native dependencies. Review the exact package list in the workflow before running:

```sh
bash ci/linux.sh /path/to/output
```

This is a maintenance reproduction instruction, not an assertion that arbitrary newer distributions have the required GTK2 headers.

## Verification

Record exact commit, platform, compiler, SDK, build logs, package names and checksums. Run the Frame C++/XRC generation checks and compare against preserved 5.21; test application behavior and re-opening old projects. Build only from a clean checkout; keep compiler outputs out of the source tree. Before releasing, verify the bundled resource archive, offline help, licenses, installer lifecycle and generated code.

Modern macOS, BSD, Windows x64/toolchain recipes are placeholders until qualified. See [modern platform plans](Modern-Toolkit-and-Platforms).
