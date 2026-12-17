# Troubleshooting

These checks are deliberately conservative; do not make destructive changes to an existing design while diagnosing the problem.

| Symptom | First checks |
| --- | --- |
| Cannot find a 5.22 download | Check [Releases](https://github.com/oodler577/DialogBlocks/releases) and [release status](Releases-and-Status). CI artifact availability is not the same as a published release. |
| Startup fails on Linux | Check architecture and GTK2 runtime availability; run from the unpacked directory. Use `ldd ./dialogblocks` on the trusted local binary to identify missing shared libraries. |
| Windows setup refuses install/update | Match the original install scope and selected destination. Close running copies. See [Installing](Installing) and [Compatibility](Compatibility). Do not delete an existing installation or project merely to bypass a warning. |
| UI controls overlap or disappear | Inspect parent/sizer membership, expansion, minimum size and margins. See [Sizers and layouts](Sizers-and-Layouts). |
| Generated program does not compile | Confirm the project's saved SDK and compiler, target architecture, generated paths and first actual compiler error. Designer and client toolkit versions can differ. |
| Regeneration overwrote or did not update output | Stop, back up files, check generation mode, markers, logs and backup files; use the [regeneration guide](Regeneration). |
| Registration prompts or obsolete support links | Check whether you are using the original historical build, CI build, or maintained candidate. Use the project issues page for new community work. Do not purchase a registration key for a maintained key-free candidate. |
| Cannot find a Perl generation option | This is planned, not released. See [wxPerl roadmap](wxPerl-Roadmap). |
| Wx cannot load / DLL error | Verify which Perl is first on PATH, architecture, Wx/Alien::wxWidgets pairing and DLL locations; see [wxPerl setup](wxPerl-Setup). |

## Report a reproducible issue

Include release/tag and exact commit where known, OS/architecture, toolkit/compiler/runtime versions, steps, expected and actual results, and a minimal non-confidential project/log. If upgrading caused the issue, identify the previous working version and whether rollback works. Remove private paths, data and credentials before publishing reproductions.

Use [GitHub Issues](https://github.com/oodler577/DialogBlocks/issues).
