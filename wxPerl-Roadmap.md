# wxPerl roadmap

**Proposed development, not a released feature.** DialogBlocks remains a C++/XRC designer in the historical and 5.22 maintenance line. wxPerl will be the first new language target, after modern native designer and environment qualification.

The goal is to make GUI development in Perl a practical end-to-end workflow, without silently migrating existing C++ or XRC projects.

## Milestones in order

1. **Preserve and maintain 5.21.** Complete the 5.22 compatibility and installation/rollback gates.
2. **Modernize the native designer.** Build and test stock wxWidgets 3.2 and 3.4; retain explicit historic target choices. Qualify Windows, macOS, Linux, FreeBSD and OpenBSD with actual results.
3. **Manage environments.** Detect compatible compilers and toolkit prefixes; support selected local wxWidgets installations, including guided MSYS2 on Windows. Keep designer, application SDK and language runtime separate.
4. **Independent wxPerl execution.** Offer optional Windows Strawberry Perl/Wx environment selection and verification with a hand-written sample. Implement Check, Run and Test before adding the generator.
5. **Perl export.** Emit executable Perl with package-local imports, typed constructor/event maps, clear diagnostics for unsupported controls, and consistent regeneration.
6. **Packaging.** Provide CPAN distribution scaffolding and ordinary entry-point/module layouts that Martha can package separately. Test on clean Windows without developer Perl on PATH.
7. **Expand coverage.** Maintain a public widget/property/event matrix and test examples; add advanced controls and further language writers only after the required tests pass.

## Planned output layouts

| Layout | Intended use |
| --- | --- |
| Single script | A self-contained `app.pl` with packages in dependency order and one application/event loop. |
| Modules | Reusable forms and a launcher; user-owned subclasses or handlers, generated modules, tests, and resource paths. A library form must not start a GUI merely because it is loaded. |

Keep design data independent of language. A widget may need different constructor parameters, event signatures and module imports in Perl than in C++. Unsupported choices should produce actionable diagnostics, not silently missing code.

## Regeneration and compatibility

Every byte outside recognized generated regions belongs to the programmer. Planned generation must preserve custom code including Unicode and mixed line endings, detect duplicate/damaged markers and external edits, and perform recoverable writes. Preserve existing supported project settings and earlier output layout contracts. Change formats only through explicit migration to a copy.

Keep editing existing `.wxg` designs in [wxGlade for Windows](wxPerl-Setup#generating-perl-with-wxglade-on-windows). DialogBlocks 5.21 and 5.22 cannot import those projects or regenerate their Perl output.

Future migration work will test project import and recognition of wxGlade Perl markers on copies. Verify that custom code survives regeneration before claiming interoperability.

## Demo and acceptance

Create a small frame with two reusable panels, a custom event handler, an image and layout controls. Generate, run, add handwritten behavior, change the design and regenerate repeatedly. Prove the handler remains intact in both layouts. Build a CPAN distribution, install and run it outside the source checkout, then import the source/distribution into Martha and verify the Windows package. Publish the actual supported Perl/Wx/toolkit versions and test evidence.

See [wxPerl setup](wxPerl-Setup), [modern toolkit and platforms](Modern-Toolkit-and-Platforms), and [tutorial index](Tutorials-and-References).
