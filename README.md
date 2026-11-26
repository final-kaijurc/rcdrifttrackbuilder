# rcdrifttrackbuilder
Kaiju RC's RC drift track builder 
# RC Track Maker

A browser-based tool for designing, measuring, and checking
radio-controlled (RC) drift track layouts. Create a track inside a
measured space, build it from editable curves or modular pieces, add
judging features and obstacles, review layout issues, and export the
design.

**Created by:** Pooria Sohi\
**Questions:** DM [@KaijuRC](https://www.instagram.com/KaijuRC/) or
[@finalKaiju](https://www.instagram.com/finalKaiju/)

## Getting started

1.  Download or keep `rc-track-maker.html` on your computer.
2.  Open the HTML file in a modern desktop browser.
3.  The application runs locally in the browser. No installation,
    server, or account is required.
4.  Choose **Example** to inspect a sample layout, or **New** to start
    from a blank track.
5.  Set the boundary and track rules, then draw or assemble your layout.
6.  Review the **Issues** panel, add clips and zones, and save the
    project.

The application is self-contained in one HTML file. Its interface states
that project data is not sent anywhere.

## Main interface

-   **Top bar:** Track name, metric/imperial units, interface scaling,
    undo/redo, example, new, open, save, PNG export, and help.
-   **Left panel:** Drawing tools, boundary dimensions, track rules,
    clips and zones, and the reusable piece palette.
-   **Centre canvas:** Track layout editor. Pan and zoom to work on the
    full space or detailed sections.
-   **Right panel:** Selection details, detected issues, clips/zones
    list, and track breakdown.
-   **Footer:** Cursor position, track length, zoom, and contextual
    hints.

Panel headings can be clicked to collapse or expand sections.

## Typical workflow

### 1. Define the available space

In **Boundary**, choose one of three boundary types:

-   **Rectangle:** Set width and depth.
-   **4 sides:** Enter the four measured side lengths and the
    bottom-left corner angle. The tool calculates the resulting shape.
-   **Custom:** Use the Bounds tool to move corners, add corners, remove
    corners, or enter side lengths.

The map can show a standard 12-inch (304.8 mm) tile grid as a visual
scale reference. It is not a snapping grid.

Length fields accept values such as `12`, `12.5m`, `40ft`, `12'6"`, and
`350cm`. Choose Metric or Imperial in the top bar to change the default
display and interpretation of unitless values.

### 2. Set track rules

Configure:

-   **Track width:** Drivable lane width.
-   **Gap between sections:** Minimum clearance between neighbouring
    track sections.
-   **Wall margin:** Minimum clearance from the boundary.
-   **Minimum corner radius:** Radius threshold used to flag tight
    turns.

Turn numbers, direction arrows, and the 12-inch tile grid can be shown
or hidden independently.

### 3. Create the track

There are two main approaches.

**Draw a track**

1.  Select **Draw** and click-drag on the canvas to trace the route.
2.  The stroke is smoothed automatically.
3.  Adjust smoothing, detail, curve tension, and control points.
4.  Finish near the starting point to create a loop.
5.  Click **Populate track** or press **Enter** to create the track
    geometry.

**Build from pieces**

Drag pieces from the palette onto the canvas. Their ends snap to nearby
free ends. You can also click a piece to attach it to the end of the
selected track.

Built-in pieces include straights, long straights, kinks, 45- and
90-degree corners, sweepers, hairpins, carousels, chicanes, esses, and a
multi-part feint. Choose a size for each piece and use the left/right
turn controls as needed.

### 4. Refine the layout

Use **Select** to select and move sections. Double-click a drawn curve
to edit its points, or double-click a piece to select its connected
chain.

For drawn curves:

-   **+ Node** adds a control point.
-   **− Node** removes a control point.
-   **Show curve handles** reveals anchors and tangent handles for
    shaping bends.
-   **Width** adjusts the inside and outside edges of a populated curve
    section independently. Add nodes to control where width changes
    occur.

The Width tool requires a populated track. Width changes affect
collision checks and attached features.

### 5. Add obstacles

Choose **Obstacle** and click the canvas to place a fixed object, such
as a column or post. Obstacles can be rectangular or circular. Set
dimensions, rotation, label, and keep-clear margin. Select an obstacle
to edit it or position it using dimensions from nearby walls.

### 6. Review issues

The **Issues** panel checks the layout for problems such as:

-   Track sections overlapping or being too close.
-   Track extending beyond the boundary or entering the wall margin.
-   Turns tighter than the configured minimum radius.
-   Conflicts with obstacles.
-   Other geometry problems, including an inside track edge folding over
    in a tight turn.

Click an issue to focus the canvas on that location. Depending on the
issue, available fixes can include Auto-nudge, Move, Push inside, Widen,
Fit, or marking an intentional crossing as a bridge/crossover.

These checks are design aids. Review the resulting layout and confirm
that it suits the real venue and track construction method.

### 7. Add drift features and markers

The **Clips & zones** tools add judging and layout references. Features
remain attached to the track when it is moved or reshaped.

-   **Inner/outer clips:** Click near the relevant track edge. Adjust
    the clip angle; the diamond handle can also be dragged.
-   **Inner/outer zones:** Drag along the track edge. Set entry and exit
    depth independently to taper the zone, and adjust entry/exit angles.
-   **Keep-out:** Place a T-shaped marker from a wall toward the track.
    Adjust its angle, stem length, and crossbar length.
-   **Initiation X:** Place an X on the track surface and adjust its
    size.
-   **Lead & chase boxes:** Place the lead-car position; the chase box
    is positioned behind it. Choose staggered, side-by-side, or in-line
    placement and adjust car size, gap, and spacing.
-   **Start/finish:** Move the chequered line along the main route or
    select the Start/finish feature and click the track. Turn numbering,
    marker numbering, and distances from start are based on this
    position.

The feature list on the right lets you select and manage placed
features. Use the visibility checkbox to show or hide clips and zones on
the canvas.

### 8. Create alternate routes

Use **Fork** to create an alternate route, such as a joker lap,
shortcut, or pit lane:

1.  Start the stroke on a populated track where the alternate route
    should leave.
2.  Draw the alternate route.
3.  Finish back on the main track to rejoin it, or finish elsewhere for
    a dead end.

The junctions follow the main track when it moves. The main loop is used
for lap length; alternate-route turns receive separate labels.

## Navigation and keyboard shortcuts

  -----------------------------------------------------------------------
  Shortcut                            Action
  ----------------------------------- -----------------------------------
  `V`                                 Select / move

  `D`                                 Draw

  `B`                                 Edit boundary

  `M`                                 Measure

  `H`                                 Pan

  `C`                                 Clips & zones

  `A`                                 Add curve node

  `X`                                 Remove curve node

  `O`                                 Place obstacle

  `W`                                 Set track width on a populated
                                      curve

  `K`                                 Draw alternate route / fork

  `T`                                 Show or hide curve handles

  `Space` + drag                      Pan

  Middle mouse drag                   Pan

  Mouse wheel                         Zoom

  `0`                                 Fit the layout in view

  `+` / `-`                           Zoom in / out

  `R` / `Shift` + `R`                 Rotate selection by 15 degrees

  `F`                                 Flip selected pieces' turn
                                      direction

  `E`                                 Edit selected drawn curve

  Double-click                        Edit a curve or select a connected
                                      piece chain

  Double-click curve while editing    Add a control point

  Right-click point                   Delete a curve point or boundary
                                      corner; right-click a curve handle
                                      to reset it

  Arrow keys                          Nudge selection

  `Shift` + arrow                     Larger nudge

  `Ctrl/Cmd` + `D`                    Duplicate selection

  `Delete` / `Backspace`              Delete selection

  `Enter`                             Populate a drawing / finish curve
                                      editing

  `Esc`                               Cancel or exit the current
                                      operation

  `Ctrl/Cmd` + `Z`                    Undo

  `Ctrl/Cmd` + `Shift` + `Z` or       Redo
  `Ctrl/Cmd` + `Y`                    

  `Ctrl/Cmd` + `S`                    Save project

  `?`                                 Open help
  -----------------------------------------------------------------------

Some shortcuts act on the current selection or active tool, so the
result depends on the current editing context.

## Saving, opening, and exporting

### Track projects

Choose **Save** or press `Ctrl/Cmd + S` to download a `.rctrack.json`
project file. The project stores the track name, units, boundary, track
rules, sections, bridges, obstacles, clips/zones, start/finish position,
and piece library.

Use **Open...** to load a project file created by RC Track Maker. The
application validates the basic project structure before loading it.

Keep the `.rctrack.json` file if you want to continue editing the layout
later. A PNG export is an image, not an editable project.

### PNG export

Choose **Export PNG** to download an image of the layout. The export
includes the track name, lap length, number of turns, track width,
boundary dimensions, and a scale bar.

### Piece libraries

The **Pieces** panel supports:

-   **Export:** Save the current piece library to a JSON file.
-   **Import:** Load piece definitions from a library JSON file.
-   **Reset:** Restore the built-in pieces.
-   **New piece:** Create a custom palette piece.

Piece libraries can also be stored inside track project files.

## Practical notes

-   Work in the same units as your venue measurements where possible.
-   Set the boundary and track rules before laying out the route.
-   Populate a drawn curve before using the Width tool.
-   Use the tile grid as a reference only; it does not snap track
    geometry.
-   Save a project file before experimenting with major edits. Undo/redo
    is available for editing operations.
-   The app warns before leaving a page when there are unsaved changes
    and the track contains sections.
-   The tool is intended for planning and visualization. Measure the
    actual site and validate clearances before building a physical
    track.

## Technical overview

-   **Format:** Single self-contained HTML file.
-   **Implementation:** HTML, CSS, and vanilla JavaScript.
-   **Rendering:** HTML Canvas 2D.
-   **Storage:** Explicit local file downloads and user-selected file
    imports; the app does not use a remote backend in the supplied
    source.
-   **Project format:** JSON (`.rctrack.json`).
-   **Image output:** PNG.
-   **Piece library format:** JSON.

No build step, package manager, or server is required to use the
supplied file.

## License and contributions

The supplied HTML file does not specify a software license or
contribution process. Contact the creator before redistributing,
modifying for commercial use, or incorporating the application into
another product.
