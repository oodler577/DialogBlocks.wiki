# Sizers and layouts

A sizer describes how to position and size child controls. It is a layout manager rather than a visible control. Using sizers lets a design adapt to different fonts, translated text, window sizes and platform widget conventions.

| Sizer | When to use it |
| --- | --- |
| Box sizer | A horizontal row or vertical column of controls. |
| Grid sizer | Regular rows and columns of equally sized cells. |
| Flexible grid sizer | Forms or grids where selected rows or columns grow independently. |
| Static box sizer | Visually group related controls within a labeled border. |

## Practical workflow

- Select the parent panel or dialog and create a suitable sizer.
- Insert controls as children of the sizer in the desired order. Nest sizers when a row belongs within a column.
- Use proportion to control allocation of extra space, expansion for filling the allotted cell, alignment for placement, and border/padding for whitespace.
- Avoid fixed pixel sizing where the toolkit can infer natural control size. Test the smallest useful window, long labels and larger fonts.
- Check that top-level containers have an assigned layout and child windows have the correct parent.

The original help includes [A brief guide to sizers](https://github.com/oodler577/DialogBlocks/blob/archive-5.21/StartingBlocks/apps/dialogblocks/manual/doc-0103.htm) and [How to resolve sizer problems](https://github.com/oodler577/DialogBlocks/blob/archive-5.21/StartingBlocks/apps/dialogblocks/manual/doc-0188.htm). See [wxWidgets tutorials](https://wxwidgets.org/docs/tutorials/) for additional layout explanations. Newer API examples may use syntax that is not available in the preserved 2.8.12 toolkit.

Future screenshots: Frame sample tree, nested box sizers and one flexible-grid example.
