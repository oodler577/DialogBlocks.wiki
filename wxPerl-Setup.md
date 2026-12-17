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
perl -MWx -e "print qq(Wx $Wx::VERSION\n)"
```

The second command loads Wx and prints its module version. If it reports a missing shared library or cannot load Wx, resolve the environment before trying GUI code. A successful module load is not proof that every widget or event works. Run an official wxPerl sample and interact with its window before marking the setup verified.

For Linux/macOS, follow the maintained binding's build notes and verify the selected Perl with its compatible native toolkit. FreeBSD/OpenBSD are planned targets; no DialogBlocks-integrated setup is claimed.

## Packaging

[Martha](https://github.com/The-Perl-Cottage-Guild/Martha) is a separate tool for Windows packaging of Perl/wxPerl projects. Initially export/run your script outside DialogBlocks and import it in Martha. The planned handoff is an ordinary script or CPAN-style application distribution, not a requirement to install Martha merely to use the designer.

**Future work:** illustrated Windows portable-bundle install, Linux/macOS setup recipes, dependency diagnostics and a tested sample. See [wxPerl roadmap](wxPerl-Roadmap).
