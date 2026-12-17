# History and handoff

## Julian Smart and Anthemion Software

Dr. Julian Smart created DialogBlocks as a GUI construction and code-generation tool for wxWidgets. Its characteristic workflow is to assemble a tree of windows, controls and sizers rather than draw fixed-size rectangles. It can turn a visual design into C++ or XRC, generate a skeleton application and work with existing compiler setups. Its code generator uses marked regions so handwritten code outside them can be retained when regenerating.

The tool was documented in the 2005 book *Cross-Platform GUI Programming with wxWidgets* by Julian Smart and Kevin Hock, with Stefan Csomor: [Appendix C, Creating Applications with DialogBlocks](https://wxwidgets.org/docs/book/Cross-Platform%20GUI%20Programming%20with%20wxWidgets.pdf#page=611). The [wxWidgets announcement of DialogBlocks 4.30](https://wxwidgets.org/news/2009/04/dialogblocks-4-30-released/) documents an earlier milestone in its development.

More of Dr. Smart's work:

- [Anthemion Software](https://www.anthemion.co.uk/)
- [Jutoh](https://www.jutoh.com/) — ebook editing and publishing.
- [Books by Julian Smart](https://www.juliansmart.com/books.html).
- [Cross-Platform GUI Programming with wxWidgets](https://wxwidgets.org/docs/book/).

## Preservation and transition

In January 2025 Julian indicated that DialogBlocks could be relicensed under a suitable open-source license. In December 2026 he supplied the 5.21 source and supporting toolkit archives and granted Brett Estrade permission to create a repository and extend the application. The original handoff included a modified Windows wxWidgets 2.8.12 tree and a Linux wxGTK 2.8.12 kit. On December 17, 2026 the maintainer confirmed authorization for public MIT redistribution of the DialogBlocks-owned code and documentation, including rebuilt binaries. This does not extend MIT to third-party material or retrospectively relicense the original installer.

The project's original author and copyright notices are preserved. Brett Estrade maintains the continuation; the first major planned new language is Perl via wxPerl. The project retains the DialogBlocks name and 5.x version line.

| Date / stage | Milestone |
| --- | --- |
| 2005 | DialogBlocks described in the wxWidgets book's Appendix C. |
| 2009 | DialogBlocks 4.30 announcement documented by wxWidgets. |
| 2025 | Author's open-source relicensing discussion. |
| October 19, 2026 | Date on the original source handoff archive, subsequently provided to the maintainer. |
| December 11–13, 2026 | Reviewed 5.21 import; key-free Windows and Linux CI baseline; private 5.22 candidate builds and licensing notice preparation. |
| December 17, 2026 | Repository opened to the public; author authorization scope confirmed by maintainer. |

## Historical archive

- [Original 5.21 archive tag](https://github.com/oodler577/DialogBlocks/tree/archive-5.21) identifies the reviewed baseline at commit `eb4de492835066f73c1e042aaa06f9457ca12ff7`.
- [Archive branch](https://github.com/oodler577/DialogBlocks/tree/archive/original-5.21) adds provenance documentation. It is not the branch for new development.
- [Source project history](https://github.com/oodler577/DialogBlocks/blob/main/HISTORY.md) records checksums, source provenance and related work.

The original source archives and original 5.21 installer are retained separately from the maintained distributions. The import is a reviewed subset, omitting historical deployment/account material and unrelated or redundant build and distribution material. The handoff itself is not presented as an unrestricted public download. See [Licensing and attribution](Licensing-and-Attribution) and [Releases and status](Releases-and-Status).
