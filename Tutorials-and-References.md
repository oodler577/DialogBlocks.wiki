# Tutorials and references

Start with the original DialogBlocks manual and Julian Smart's book; use general wxWidgets materials for the concepts behind the designer. External material may describe older or newer versions. Check the date, toolkit and target binding before copying code.

## DialogBlocks-specific

| Resource | What to learn |
| --- | --- |
| [Cross-Platform GUI Programming with wxWidgets](https://wxwidgets.org/docs/book/) | Julian Smart and coauthors' comprehensive wxWidgets book. Appendix C is dedicated to DialogBlocks; other chapters explain events, custom dialogs, sizers and XRC. |
| [Appendix C — Creating Applications with DialogBlocks (PDF)](https://wxwidgets.org/docs/book/Cross-Platform%20GUI%20Programming%20with%20wxWidgets.pdf#page=611) | Historical illustrated introduction to designing, generating, building and running applications. Page 575 in the printed book. |
| [Original offline manual source](https://github.com/oodler577/DialogBlocks/tree/archive-5.21/StartingBlocks/apps/dialogblocks/manual) | Original help topics; the 5.21 packages have CHM (Windows) / HTB (Linux) help. Open HTML files locally in a browser if GitHub shows source instead of formatted help. |
| [DialogBlocks C++/wxWidgets demonstration (Russian, 2023)](https://www.youtube.com/watch?v=vhmAMaRao5M) | Third-party visual walkthrough. Language and toolchain differ from the current project; use it for orientation, not as verified installation instructions. |
| [Sample projects](Sample-Projects) | Practice on copied reference designs. |

Selected manual topics:

- [Getting started](https://github.com/oodler577/DialogBlocks/blob/archive-5.21/StartingBlocks/apps/dialogblocks/manual/doc-0018.htm)
- [Project settings](https://github.com/oodler577/DialogBlocks/blob/archive-5.21/StartingBlocks/apps/dialogblocks/manual/doc-0077.htm)
- [A brief guide to sizers](https://github.com/oodler577/DialogBlocks/blob/archive-5.21/StartingBlocks/apps/dialogblocks/manual/doc-0103.htm)
- [Generating code](https://github.com/oodler577/DialogBlocks/blob/archive-5.21/StartingBlocks/apps/dialogblocks/manual/doc-0141.htm)
- [Event handlers editor](https://github.com/oodler577/DialogBlocks/blob/archive-5.21/StartingBlocks/apps/dialogblocks/manual/doc-0155.htm)
- [How to compile and run your project](https://github.com/oodler577/DialogBlocks/blob/archive-5.21/StartingBlocks/apps/dialogblocks/manual/doc-0202.htm)
- [Command-line options](https://github.com/oodler577/DialogBlocks/blob/archive-5.21/StartingBlocks/apps/dialogblocks/manual/doc-0088.htm)

These are historical reference topics. In particular do not follow obsolete purchase/registration links or download old compilers blindly.

## wxWidgets

- [Official tutorial index](https://wxwidgets.org/docs/tutorials/) — hello world, sizers, and more.
- [wxWidgets documentation](https://wxwidgets.org/docs/) — API and manuals; select the release relevant to your target.
- [wxWidgets releases](https://github.com/wxWidgets/wxWidgets/releases) — upstream toolkit sources, changes and release notes.
- [wxWidgets book](https://wxwidgets.org/docs/book/) — chapters 2/3 for events and startup, chapter 7 for layout, chapter 9 for dialog and XRC design.

## wxPerl

- [wxPerl original tutorial](https://wxperl.sourceforge.net/tutorial/tutorial1.html) — historical concepts, Perl objects, controls and events.
- [wxPerl documentation and tutorials](https://wxperl.sourceforge.net/documentation.html) — legacy manuals and further links; modern APIs can differ.
- [Maintained wxPerl repository (Johan Vromans)](https://github.com/sciurius/wxPerl) and [releases](https://github.com/sciurius/wxPerl/releases) — current binding source, notes and testing.
- [Alien::wxWidgets releases](https://github.com/sciurius/perl-Alien-wxWidgets/releases) — native toolkit discovery/build dependencies for compatible Wx releases.
- [Wx on MetaCPAN](https://metacpan.org/pod/Wx) and [Wx::Demo](https://metacpan.org/pod/Wx::Demo) — module and examples; confirm versions before using.
- [wxGlade 1.1.1 for Windows x64](https://github.com/oodler577/wxGlade/releases/tag/v1.1.1-win.1) — community installer and portable ZIP with Python included. Follow the [wxPerl setup guide](wxPerl-Setup#generating-perl-with-wxglade-on-windows) to generate Perl and package the result with Martha.
- [wxGlade source-generation reference](https://wxglade.sourceforge.net/docs/source_code.html) — useful design comparison for the future Perl export workflow.
- [Martha](https://github.com/The-Perl-Cottage-Guild/Martha) — separate Windows Perl application packager (not a current DialogBlocks plugin).

## Help improve this page

Suggest a publicly accessible link with title, author, date, supported version/binding, language, and what a learner will accomplish. Prefer original documentation over reposts. Link to third-party resources instead of copying them wholesale.
