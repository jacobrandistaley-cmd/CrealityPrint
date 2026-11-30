# About this fork

Changes from CrealityOfficial/CrealityPrint:

- **"Maximum width of a segmented region"** is shown in Process → Others → Advanced
  (it was hidden; the slicer already supported it). It limits how far colour painted on a
  part's sides reaches into the part, so a thin outer skin of one colour around an inside of
  another colour can be printed. With a 0.4 mm nozzle, set it to the outer wall line width
  (e.g. 0.42 mm) for a one-line skin. Greyed out while "Interlocking beam" is on.
- The Windows build uploads the built program: Actions → the "Build all" run → Artifacts →
  `CrealityPrint-Windows-…` (a zip; unzip and run `CrealityPrint.exe).`.
