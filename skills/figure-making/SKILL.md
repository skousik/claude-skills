---
name: figure-making
description: House rules for making and revising figures in technical papers and documents (robotics, control, ML, applied math). Covers layout and composition (left-to-right panels, timestep panels plus a summary plot, equal panel heights, panel labels on one baseline, tight crops, direct labels at curve ends, leader lines, short parallel wording for titles and labels, grouped panels, equal block sizes in block diagrams, a mock-up of the whole figure first, whole-versus-part feedback), schematics of mathematical objects (conserved quantities, varied instances, samples that follow a density, surfaces in oblique view, a flow over time in one panel), drawn scenes and illustrations (one reserved style for the figure's subject, outlines, people drawn from rounded shapes instead of stick figures, recurring characters, plausible poses, relative scale, semi-transparent overlay regions, ends of bands and arrows), TikZ drawings, size and fonts (final printed width, the paper's font family such as Times New Roman for IEEE, embedded fonts), figure captions, figures for key constructions, front figures, simulation renders and timelapses, photos and video frames under double-blind review, and provenance from scripts. Includes a matplotlib style helper (scripts/figstyle.py). Use this skill whenever you create, edit, restyle, or review any figure, plot, render, timelapse, diagram, illustration, TikZ drawing, or figure caption for a paper, proposal, report, or slide, even if the user only says "make a plot of this", "fix the whitespace", or "the labels look off". For the choice of chart form and color palette validation, also use the dataviz skill.
---

# Figure Making

These rules apply to every figure in a technical paper or document, whatever tool draws it (matplotlib, TikZ, a renderer, a photo).
The `technical-writing-style` skill covers the prose around figures; this skill covers the figure itself and its caption.
For the chart form and for validating a color palette, also follow the `dataviz` skill.

## Before making a figure

1. **Read the paper's format.** Find the document class, the column and text widths, the body and caption font family and size, and whether review is double-blind. IEEE two-column: column width about 3.5 in, text width about 7.16 in, Times body text, 8 pt captions.
2. **Find the claim.** Name the one point a reader should take from the figure, and the text that will cite it. A figure with no claim in the text is cut or moved to the appendix.
3. **Use a script.** Every figure comes from a script in the repository, which writes to a gitignored output folder. Leave a LaTeX comment next to `\includegraphics` naming the script and the commit, so numbers in the caption and text can be traced back. When one script draws several figures with random elements, give each figure its own seeded random stream, so a change to one figure does not move the random elements of another.
4. **Mock-up first.** For a figure with several panels, compose a rough version of the whole figure at its printed size before refining any single panel. The mock-up shows whether the medium works (line drawing, render, photo) and whether the panels read together, which a polished panel on its own does not.
5. **Whole or part.** Before revising a figure, ask the user whether they prefer to give feedback on the whole figure first or on its parts (a panel, a subfigure, a callout, a zoom-in box). Then follow the order they choose.

## Layout and composition

**Panels.** A multi-panel figure reads entirely left to right, with no panel order the reader has to work out.
For a result that evolves over time, show at most three or four timestep panels, then put the plot of the measured quantity (e.g. ground truth vs. computed probability over time) as the rightmost panel, beside the visualization it summarizes, instead of in a separate figure or in place of yet another timestep.
Run only as many steps as the figure and the claim need.

**Whitespace.** Minimize it.
- Panels share axes and a legend where they can, and no panel is included just to fill a grid.
- Give side-by-side panels the same height and bottom edge. In matplotlib, place axes by size in inches (`figstyle.inches`) instead of relying on a grid with fixed-aspect panels, which leaves gaps around square images and equal-aspect plots.
- Size an image panel to the image's own aspect ratio at the shared panel height, and crop the image itself to its content.
- Crop margins tightly, especially at the top and bottom and above the caption (`bbox_inches="tight"` with a small pad, or explicit figure dimensions that fit the panels).
- In a grid of scenes, size each scene to fill its cell. If a scene leaves much of its cell empty, enlarge its subject or choose a subject that fills the cell, instead of leaving the gap.

**Panel labels.** Put the labels ((a), (b), …) on one baseline, all aligned the same way (`figstyle.panel_titles`). Never let per-axes titles float at different heights.

**Labels on the data.** Label curves directly at their right-hand ends, or beside a marker, instead of with text floating in the middle of the plot. Keep text in ink colors (black or dark grey), never in the series color (proposals are an exception, see *Figures in proposals*).

**Leader lines.** When a label cannot sit beside what it names, join the two with a thin leader line.
- Slant every leader; a leader that is exactly vertical or horizontal reads as an axis, a tick, or an edge of the drawing.
- Leave a small gap between the leader and its word, and another between the leader and the outline it points to. A leader that touches either one looks messy.
- The exception is a leader to something inside a shape (a point, a mark): it crosses the shape's outline and stops just short of its target, which shows that it names the thing inside and not the shape.
- When one label names a class of small things, such as the points in a scatter, fan two or three leaders from the label to different members.

**Words in a figure.** Write panel and box titles as very short noun phrases ("Error Bounds", "Filter Design"), not as verb phrases or clauses ("how much the estimate can miss").
Give sibling labels the same grammatical form, so a row of sub-panel labels reads as one list.
Drop a prefix or abbreviation that distinguishes nothing in this document.
Keep two neighboring labels far enough apart that they do not read as one phrase; it is not enough that they do not overlap.

**Legends.** By default, include a legend in a plot, especially a plot derived from data.
After drawing it, assess whether the legend makes the plot look cluttered; if it does, ask the user whether they want the legend or not, instead of removing it silently.

**Annotations.** Use otherwise-empty space for annotations that help the reader (an equation relating the panels, such as $Z = Z_1 \oplus Z_2$, or an operator symbol between inputs and output).
Separate panels with thin light-grey rules where adjacent panels could be read as one.
Drop a plot whose curves coincide and carry no information; report it in a sentence or a table instead.

**Sketch plots.** A schematic curve inside a diagram still needs axes with a word on each, or the reader cannot tell what the curve measures.
If it compares two curves, give it a small legend made of line samples with text in ink color.

**Consistency.** Use one color per object across the whole paper (the same blue for the same set in every figure), and keep method figures in the same visual conventions (colors, symbols) as result figures.
Within a figure, when every panel shows the same kind of object (a certified set, a prediction, an error region), reserve one color and one line style for that object, and use them for nothing else in the figure.
A reader can then find the figure's subject in each panel at a glance.
A color can also stand for a concept that recurs (one color for every kind of error, another for every guarantee) or for a group of panels (one per objective or per method); once assigned, it keeps that meaning in every figure of the document.
Similarly, when two figures show the same kind of object, draw it with the same marks in both (the same dots for samples, the same outline for a set), so the figures read as one system.

**Grouped panels.** When panels fall into groups (one group per objective, per method, or per stage), put each group in a box tinted with the group's color, and give the panels inside it white backgrounds, so the drawings stay readable and the tint still marks the group.
When every group has the same rows, name each row once, in rotated text at the left edge of the figure.
A statement that unifies all groups goes in a thin band across the top; a band costs less height than a wide brace.

**Block diagrams.** Give blocks that are aligned vertically (one column) the same width, and blocks that are aligned horizontally (one row) the same height.
Choose the size from the block with the longest text, so that no text nearly touches the sides of its block; in a small diagram, one size for every block is simplest.
The exception is a large block that contains sub-blocks: the large block takes the width or height of its neighbors, and its sub-blocks are smaller, with an even margin inside it.

## Drawn scenes and illustrations

These rules apply to drawn scenes (line drawings of robots, people, and objects), whatever tool draws them.

**Outlines (a suggestion, not a rule).** In a line drawing, consider giving every filled shape the same outline (one color, one weight), since a shape that alone lacks an outline can look unfinished next to its neighbors.
Leaving some or all shapes without outlines is also a valid visual style; choose it on purpose and apply it consistently.

**Objects with mass have area (a suggestion; ask the user).** One possible style for a line drawing is to draw every object that has mass as a shape with nonzero area, not as a bare line: a table leg is a thin rectangle, and a drill or a nail is a thin outlined bar.
In this style, bare lines are kept for things without mass, such as a path, a ground line, or a boundary.
Ask the user whether they prefer this style before applying it.

**Recurring characters.** Draw a character that appears in several panels (a robot, a person) once, as a reusable part with fixed proportions, and place that part in each panel.
Check that its proportions are plausible, for example equal link lengths on a robot's two arms, since a reader notices a limb that changes length between panels.

**Drawn figures of people.** Avoid stick figures. Aim instead for figures built from rounded rectangles, like the ones on bathroom signs: draw each limb as a rounded bar, not a single line.
Join the parts that belong to one garment or one body (torso and arms, the two trouser legs), so no outline divides them.

**Plausible poses.** Check each pose against how the task is done: where the elbows sit, how a tool or cup is held, and whether a limb passes through the body or hides the object it holds.
Fix a pose that a person who does the task would find odd, even if the drawing is otherwise clear.

**Relative scale.** Within a scene, keep objects at believable sizes relative to each other (a person against a car, a hammer against an arm), since a wrong relative size is noticed before anything else in the scene.
The exception is a manipulation scene, where the tool or the manipulated object may be drawn larger than life for emphasis.

**Overlays.** When a region is drawn over other objects, fill it with a semi-transparent color, so the objects behind it stay visible.
Examples of such regions are a certified set, a reachable set, and a field of view; these are examples only, and the same objects need no transparency when nothing lies behind them.
Check the fill against every background it crosses, and raise its opacity over a dark background.
When an overlay region sits on or inside an object, shape its edge to follow the object's edge, and center the detail it surrounds inside it.
A box that cuts across a curved surface, or a detail off to one side of its region, reads as a drawing mistake.

**Ends of bands and arrows.** When a band or tube connects two objects (a corridor between two bodies, a path between two places), run its ends behind those objects, so the reader does not see where it stops.
Similarly, when an arrow ends at an object, let the tip of the arrowhead just touch the object, with no gap between them.

## Schematics of mathematical objects

These rules apply to drawings that explain a definition or a construction (a set, a density, a flow, an operation), as opposed to plots of data.

**Shapes of the right kind.** Draw each object as the kind of object the math uses: a constraint set as a polytope or an ellipse if that is what the method computes with, not as a plain rectangle.
Give a generic agent a mark for its heading, such as a small triangle inside a circle.

**Conserved quantities.** A reader compares sizes across the steps of a schematic.
If a quantity is constant in the math (the volume under a density, the number of samples, a total length), keep it constant in the drawing, unless its change is the point of the figure.
Compute it in the script and set the drawn sizes from it; do not set them by eye.

**Varied instances.** When the figure introduces a general object, vary the instances it shows (one symmetric, one skewed, one with two peaks; one convex, one not).
If every instance looks like the same special case, the reader takes the special case for the definition.

**Samples.** Dots that stand for samples of a density follow that density: draw them from it, or place them so that they gather where it is high.
With only a few dots, use a low-discrepancy sequence or stratified draws, so that their clusters come from the density and not from chance.
A schematic may bunch the dots more tightly than a true draw would, to make the shape readable.

**Surfaces in oblique view.** Draw a surface over a region (a density on its support, a cost over a workspace) as one silhouette outline with a fill that fades toward the base.
Stacked slices and tall side walls are hard to read at small size.
Draw the region itself as an outline on the ground, and label the surface and the region separately.

**A flow over time in one panel.** To show an object that changes continuously, draw the key time steps at full opacity and the steps between them as pale overlapping shapes, in a left-to-right sweep.
Put a time axis with a tick under each key step, and name each operation in the interval between two ticks.

## TikZ drawings

- Line widths do not scale with `scale`, so choose them for the printed size and check thin parts after scaling.
- A `pic` placed inside a scaled `pic` or scope needs `transform shape` to take the parent's scale.
- To draw a union of shapes with one outline, draw every dark edge stroke first and every fill after.
- Define the figure's colors and styles once, at the top of the file, and reuse them.

## Size and fonts

**Final printed width.** Make each figure at its final printed width (a one-column figure at the column width, about 3.5 in. in IEEE two-column format; a two-column figure at the text width) and include it at that same width, so text in the figure appears at the same size as the caption.
Do not stretch a column-sized figure across the page or shrink a page-sized one into a column.
A figure that does not need two columns goes in a one-column `figure`.

**Font family.** Match the paper.
- For IEEE and other Times-based classes, use Times New Roman for text and STIX for math (`mathtext.fontset = "stix"`).
- For a paper in Computer Modern, use Computer Modern (`text.usetex` or the `cm` math font set).
- Never leave matplotlib's default DejaVu Sans in a paper figure.

**Sizes.** Use about 8 pt for labels and 7 pt for tick labels, so figure text matches the 8 pt caption.

**Embedding.** Embed TrueType fonts (`pdf.fonttype = 42`), since some publishers reject Type 3 fonts.

**Vectors.** Save PDF for plots and diagrams. Rasterize only dense parts (heatmaps, renders, photos) inside the PDF (`rasterized=True`), at 300 dpi or more.

`scripts/figstyle.py` sets all of this: `use_paper_style()`, `inches(fig, x, y, w, h)`, and `panel_titles(fig, axes, labels, y_in)`. Copy it next to the figure scripts.

## Captions

Figure captions are short. They say what is shown: the objects, the encoding by color, line style, or panel, and the one point to take away.
Definitions, derivations, limiting cases, and parameter values belong in the text that cites the figure.
The exception is the front figure, whose caption may be self-contained so it can be read before the paper.

Start with a noun phrase naming the figure ("Impulse cone at the hammer face for the current strike."), then give one sentence per panel ("(a) …", "(b) …"). Panel labels inside captions may take a colon.

## Figures for key constructions

Aim for a figure for every key construction or proof idea (a decomposition, a covering, a geometric bound, an operation on the paper's objects), placed beside the text that develops it.
Make them first and cut later if space requires.
This matters especially in theory papers, whose method sections otherwise have no figures.

## Front figures

In IEEE two-column format, the usual front figure is one column wide and sits at the top of the second column on page one, beside the abstract, not above it in the first column. `\suppressfloats[t]` before the figure at the start of the introduction achieves this.
A two-column teaser figure is also welcome when the content suits it. It goes between the title and authors and the text, above both the abstract and the introduction.

## Figures in proposals

Proposal pages are few and reviewers skim, so these figures are denser than paper figures, and each should make its point without the text.
Every other rule here still applies, including Times text; the exceptions are:

- **Shape:** use a short strip across the full text width (about 1.3 to 2 in. tall), or a figure of about half the width with text wrapped around it. A tall figure with empty areas costs page space that the text needs.
- **Density:** let panels almost touch, put time stamps and method names inside the panels, and crop each scene to where something happens. Where it stays readable, draw all methods over one scene instead of giving each method its own row.
- **Colored labels on the data:** a label may take the color of the object it names, so that a reader can skip the legend. Check that it is readable at the printed size.
- **Verdicts:** short remarks on the data ("too conservative", a check mark or a cross for each criterion) are welcome, if the numbers behind them are in the figure, the caption, or the text.
- **Captions:** they may be longer than in a paper, since some reviewers read only the figures. State the takeaway, and what is still missing if the figure shows preliminary work.
- **Page budget:** on a page with a hard limit, every line of caption and every tenth of an inch of figure height displaces text. After changing a figure's size or caption, compile and check that the page still fits. While a figure file is not yet in the document, hold its place with an empty frame of the printed size, so the page layout is already correct.

## Renders, timelapses, and photos

**Renders.**
- **Camera:** choose a view perpendicular to the main motion and frame the subject tightly. Try a few angles at low resolution and pick one by looking.
- **Occluders:** make tools and other occluders translucent so a construction drawn inside them (a cone, a set, an arrow) stays visible.
- **Constructions:** draw constructions with thick lines and arrows in the paper's colors, and check that lighting has not shifted those colors. For regions drawn over other objects in a line drawing, see *Overlays* under *Drawn scenes and illustrations*.

**Timelapses.** Ghost earlier poses with increasing opacity and draw the key pose (e.g. contact) opaque. Use three or four poses, and place the summary plot to the right, as in the timestep rule above.

**Photos and video frames.**
- **Double-blind review:** crop out faces, and blur logos, badges, name tags, lab signage, and anything else that identifies the authors or institution. Check every frame in the figure.
- **Disclosure:** say in the caption if a background was removed or edited.
- **Source:** use the original capture, not a re-encoded or slowed export.

## Final check

After every change to a figure, render it at its printed size and look at the result before reporting the change or handing the figure over, since code that compiles can still draw the wrong thing. Check:
- panels have equal heights and labels sit on one baseline;
- no text collides or floats away from what it labels, and no two labels read as one;
- leader lines are slanted, with a gap at each end;
- quantities that the math conserves look conserved;
- margins are tight;
- the font matches the paper;
- colors are consistent with the other figures;
- double-blind anonymity holds;
- every number in the caption or the citing text matches the script's output.

When handing the figure back, say what still looks weak, so the user can decide whether it matters.
