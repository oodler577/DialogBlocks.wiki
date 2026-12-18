# Setting up wxPerl

**Starter page.** You can learn and develop wxPerl applications independently today. DialogBlocks integration, local runtime installation and Perl generation are roadmap items. Do not look for a Perl output option in 5.21/5.22.

## Windows

Use a compatible portable Strawberry Perl build with Wx, or install a compatible Wx/Alien::wxWidgets pairing following the binding maintainer's instructions. The project plans to make the Windows environment selectable from DialogBlocks, with an optional checked installation flow. Do not mix DLLs from different toolkit/compiler architectures.

- [Strawberry Perl](https://strawberryperl.com/)
- [wxPerl releases](https://github.com/sciurius/wxPerl/releases)
- [Alien::wxWidgets releases](https://github.com/sciurius/perl-Alien-wxWidgets/releases)
- [Perl/Wx tutorials](Tutorials-and-References)

The planned Windows baseline is a portable Strawberry Perl 5.42-era build with a matching modern Wx and wxWidgets 3.2.x toolkit; publish the exact version only once the selected bundle and application pass verification.

## Verify your selected runtime

Open a shell in that installation's configured environment. Run:

```sh
perl -v
perl -MWx -e "print Wx->VERSION, chr 10"
```

The second command loads Wx and prints its module version. If it reports a missing shared library or cannot load Wx, resolve the environment before trying GUI code. A successful module load is not proof that every widget or event works. Run an official wxPerl sample and interact with its window before marking the setup verified.

For Linux/macOS, follow the maintained binding's build notes and verify the selected Perl with its compatible native toolkit. FreeBSD/OpenBSD are planned targets; no DialogBlocks-integrated setup is claimed.

## Generating Perl with wxGlade on Windows

For visual design with Perl output today, use **wxGlade 1.1.1** alongside DialogBlocks. The two designers use separate project formats. DialogBlocks 5.21 and 5.22 generate C++ and XRC. Support for importing wxGlade designs and generating Perl is on the [wxPerl roadmap](wxPerl-Roadmap).

- [Windows x64 installer](https://github.com/oodler577/wxGlade/releases/download/v1.1.1-win.1/wxGlade-1.1.1-win64-setup.exe) adds a Start menu entry and offers a desktop shortcut.
- [Portable ZIP](https://github.com/oodler577/wxGlade/releases/download/v1.1.1-win.1/wxGlade-1.1.1-win64-portable.zip) runs from an extracted folder. Open `wxgladew.exe` for the designer or use `wxglade.exe` at the command line.

The [community Windows release](https://github.com/oodler577/wxGlade/releases/tag/v1.1.1-win.1) includes Python 3.10.11 and wxPython 4.2.1, so the designer needs no separate Python installation. The packages are unsigned and Python 3.10 has reached end of life. Use trusted projects and check the [SHA-256 sums](https://github.com/oodler577/wxGlade/releases/download/v1.1.1-win.1/SHA256SUMS.txt).

Save the design in wxGlade as a `.wxg` file, select **Perl** and choose **Generate Code**. Run the resulting application with the Strawberry Perl and Wx environment verified above.

## Packaging

[Martha](https://github.com/The-Perl-Cottage-Guild/Martha) packages wxPerl applications for Windows. Import the Perl entry script or the folder containing the script, modules and resources. Keep the `.wxg` file for editing the design and the `.wxp` file for rebuilding the package.

See [Martha’s wxGlade walkthrough](https://github.com/The-Perl-Cottage-Guild/Martha/blob/master/docs/wiki/Home.md#using-wxglade-on-windows) for an example that keeps the event handler in a separate Perl file when you regenerate the window.

**Future work:** illustrated Windows portable-bundle install, Linux/macOS setup recipes, dependency diagnostics and a tested sample. See [wxPerl roadmap](wxPerl-Roadmap).
