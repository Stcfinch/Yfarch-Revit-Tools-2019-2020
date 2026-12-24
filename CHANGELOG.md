# Changelog

## v2026.12.24 - 2026-12-24

- Published a single [Windows installer](https://github.com/Stcfinch/Yfarch-Revit-Tools-2019-2020/releases/download/v2026.12.24/Yfarch-Revit-Tools-2019-2020_Setup.exe) with its SHA-256 in the release notes.
- Added optional 5 mm grid spacing correction, revision clouds for adjusted grids and alignment to building crop limits. See the [grid and connection guide](updates/2026-12-24.md).

## v2026.12.23 - 2026-12-23

- Integrated the Revit 2019 compatibility build of Delures Revit MCP v2.2.0 into the offline installer. Revit 2020 retains its existing connection.
- The 2019 Connection command now shows service status, controls the current session and opens the activity panel. The service starts with Revit when installed.
- Setup verifies the bundled files, checks for conflicting registrations and preserves the other Revit version's binaries. See the [installation and connection guide](updates/2026-12-23.md).

## v2026.12.22 - 2026-12-22

- Restored alphanumeric support for two-part beam schedule wildcards such as `Bn-n` and `Gn-n`, fixing missing sizes for marks such as `BD-1` and `BA-1`.
- Applied the same compatibility to parsed schedules and cached entries while preserving explicit-size priority, case sensitivity, suffix rules, and the existing button order.
- Verified 58 previously missing size matches and preserved 103 successful matches in the B2 floor report; the full comparison run passed 1024 checks.
- Added an illustrated feature guide with 30 screenshots covering modeling, joining, numbering, dimensioning, view naming, and sheet placement settings.

## v2026.12.15 - 2026-12-15

- Added F, C and c beam prefixes to size-first schedules, including mixed mark cells.
- Kept existing schedule parsers, case and suffix distinctions, aligned-row checks, and column exclusions.
- Verified two floor samples and 18 reference schedules containing 234 size declarations.

## v.2026.12.14.2 - 2026-12-14

- Added grid numbering direction and starting-label settings, including previews, alphabetic rollover, and checks for conflicts with existing grid names.
- Updated grid-spacing warnings and reports to use the selected grid labels.
- Changed parking numbering to start from an endpoint picked on the route, with endpoint snapping, retry for invalid picks, cancellation before changes, and selection of the first numbered parking space.
- Added independent grid and parking numbering tests, and updated the Chinese and English instructions.

## v2026.12.14 - 2026-12-14

- Recognized beam size tables without category headings when at least two size and mark rows align in the CAD model space.
- Matched suffixed beam mark patterns such as `Bna` and `gnp` before broader patterns; narrowed numeric wildcard matching to avoid unintended marks.
- Updated the structural beam instructions for Revit 2019 and 2020.

## v2026.11.05 - 2026-11-05

- Improved automatic sheet placement for Revit 2019 and 2020: edited crop bounds now determine view size, spacing, and the 3 cm bottom gap.
- Corrected title block blank-area bottom detection and migrated existing local placement profiles when loaded.
- Aligned each view in a row independently, preserved configured row spacing, and aligned the left edges of equal-size row patterns such as 2×2.
- Compared crop-based row arrangements against the calibrated title block area; if a trial viewport overflows the top edge, the add-in tries another arrangement or title block.
- Kept placed sheets when viewport annotations extend beyond the detected area, with a warning in the placement report.

## v2026.11.04 - 2026-11-04

- Added separate Revit 2019 and 2020 builds in one installer.
- Added the 「永豐工坊」 ribbon, Chinese panel names, and feature icons.
- Added view crop, view naming, and title block detection for automatic sheet placement.
- Improved structural beam workflows and updated the installation guide.

## v1.0.0 - 2026-05-28

Initial public release.

- Added Yfarch BIM Pro Tools for Revit 2019 installer package.
- Added public download and installation instructions.
- Added Revit 2019 support notes.
