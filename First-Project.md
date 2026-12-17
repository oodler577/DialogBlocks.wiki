# Your first project

Starter guide for the 5.21/5.22 C++ and XRC workflow. The menu labels and available toolchains can differ between builds; consult the original [New project dialog](https://github.com/oodler577/DialogBlocks/blob/archive-5.21/StartingBlocks/apps/dialogblocks/manual/doc-0073.htm) help topic for screenshots and options.

## Exercise: a small frame with a label and button

1. Create a new, empty project in a directory you own, or copy the included Frame project. Choose the intended wxWidgets version and C++ output.
2. Create a top-level frame and a panel (or follow the Frame sample). Give the frame a descriptive title.
3. Add a vertical box sizer inside the panel. Add a static text label and a button as children.
4. Choose padding/borders and expansion properties. Preview the design and resize it. Confirm that controls remain visible and do not overlap.
5. Set a meaningful button ID. Open the event-handler editor and create a button-click handler. See [Events and application code](Events-and-Application-Code).
6. Save the project. Generate the source in merge mode. Inspect both the generated files and marked source sections.
7. Select the SDK/compiler and build. Run the executable. Confirm that resizing and the button event behave as intended.
8. Change the label in the designer, regenerate and rebuild. Verify that the hand-written event logic is retained.

Start with the C++ target, then try XRC in a separate output directory. XRC is a resource representation: a client application is still needed to load and use it.

**Planned additions to this guide:** annotated screenshots, exact menu steps per maintained build, and one reproducible complete build command for each qualified compiler. Do not assume the modern SDK installation wizard or Perl generator exists yet.
