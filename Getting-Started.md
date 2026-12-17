# Getting started

DialogBlocks models a wxWidgets interface as a hierarchy of windows, panels, sizers, controls and events. The designer edits the project; the generated application is compiled and run with its own toolkit and compiler. You do not need a compiler just to open and explore a supported prebuilt designer.

## Choose your path

1. Download a platform-appropriate package from [Releases](https://github.com/oodler577/DialogBlocks/releases). Check [release status](Releases-and-Status) and read the [installation page](Installing).
2. Start the designer, then open the bundled help. The original manual has a **Getting started** topic, sizer guidance, generation settings and compiler setup instructions. See the [tutorial index](Tutorials-and-References).
3. Open a copy of the Frame sample. Study the project tree, visual preview, property editor and generated files. See [sample projects](Sample-Projects).
4. Create a tiny new project following [First project](First-Project). Learn [sizers](Sizers-and-Layouts) and [events](Events-and-Application-Code).
5. Set a valid target toolkit/compiler before building the generated C++ program. [Building from source](Building-from-Source) concerns building the designer itself; it is not a required first step for using it.
6. For a Perl project today, learn wxPerl and use an independently configured runtime. Direct Perl code generation is a future DialogBlocks feature; see [wxPerl setup](wxPerl-Setup).

**Working with an existing project?** Back it up before opening it in a candidate. Keep original target settings and use merge mode when regenerating. [Compatibility and rollback](Compatibility) explains the testing procedure.

This starting page intentionally focuses on the historical and maintenance features. Updated platform-specific illustrated walkthroughs will be added as each environment is verified.
