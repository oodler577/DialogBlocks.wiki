# Modern toolkit and platform plans

**Roadmap — not current support.** The historical 5.21/5.22 maintenance work uses the supplied modified wxWidgets 2.8.12 on Windows x86 and wxGTK 2.8.12 on Linux x86-64 GTK2. Do not infer support for stock modern wxWidgets or additional operating systems from this work.

## Three separate environments

- **Designer runtime:** the wxWidgets version used to build DialogBlocks itself.
- **C++ / XRC target:** the toolkit API/SDK and compiler for the generated client application.
- **Language runtime:** the interpreter, binding and native libraries used by a generated program, e.g. Perl/Wx.

A prebuilt designer should be usable without a compiler or Perl. Existing projects should keep their desired target settings. An SDK upgrade is a user choice, not an automatic conversion.

| Line | Plan |
| --- | --- |
| Modified 2.8.12 | Preserve historical reference and maintenance build. |
| Older legacy and transitional 2.x/3.0/3.1 releases | Preserve saved choices; report tested or unavailable combinations honestly. |
| 3.2.12 and 3.4.0 | Planned native port and verification baselines; test 3.2 and 3.4 in parallel, promote 3.4 after qualification. |
| 3.3.x development series | Transitional tests when useful; no blanket support claim. |

Planned work: out-of-tree CMake/Ninja builds, compiler/SDK discovery, local installation with side-by-side prefixes, and validated Windows GCC/MSYS2 and Clang environments. On macOS use Cocoa; on Unix use the appropriate current native toolkit. Windows and Linux first, with early macOS/BSD trials.

## Qualification matrix

| Platform | Status |
| --- | --- |
| Windows x86 | Historical MSVC Unicode CI baseline; 5.22 candidate CI success documented. |
| Linux x86-64 | Historical GTK2 CI baseline; 5.22 candidate CI success documented. |
| Windows x64 / modern SDK | Planned. |
| macOS | Planned modern qualification, not a verified release. |
| FreeBSD | Planned modern qualification. |
| OpenBSD | Planned modern qualification. |

Report actual CI runs for each supported compiler/OS/SDK, including failures and limitations. Test a generated sample, real events and preservation of existing projects, not just successful compilation of the designer. See [building from source](Building-from-Source) and [compatibility](Compatibility).
