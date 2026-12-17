# Events and application code

A visual interface is only part of a program. Application code responds to events, validates input, performs work and updates controls. Keep the design and handwritten logic separate enough to regenerate safely.

## C++ exercise

1. In a copy of the Frame or Acme project, select a button and assign a stable, meaningful identifier.
2. Open the event-handler editor; select the supported button-click event and declare an appropriately named handler.
3. Generate the source in merge mode. Inspect the event table/binding, declaration and method skeleton generated for your chosen target.
4. Add a small behavior to the method body in a user-owned location; for example update a label or show a short status message.
5. Build and run. Click the button and check the resulting state.
6. Change the layout in DialogBlocks and regenerate. Rebuild and click again. Compare the handwritten code.

See the original [Event handlers editor window](https://github.com/oodler577/DialogBlocks/blob/archive-5.21/StartingBlocks/apps/dialogblocks/manual/doc-0155.htm) help, [regeneration guidance](Regeneration), and the [wxWidgets book](https://wxwidgets.org/docs/book/) event-handling chapters.

## XRC and future Perl

XRC contains resource descriptions and does not replace the client application's event-handling code. Associate loaded resources with stable IDs and attach event handlers in the client.

The planned wxPerl writer will generate Perl-level constructors and event bindings, with overridable instance methods and protected handwritten sections. It is not implemented in the preserved 5.21/5.22 C++/XRC writer. See [wxPerl roadmap](wxPerl-Roadmap).

This is a starter outline; version-specific screenshots and compilable complete examples will follow.
