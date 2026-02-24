TIRONIAN VIEWER v1
NAL 442 — Plates 001–088
Release Date: 2026-02-24

DESCRIPTION
-----------
TIRONIAN VIEWER v1 is a self-contained offline image viewer for the
Tironian Psalter (Paris, BnF n.a.l. 442), Plates 001–088.

This release includes:
- 88 full plate images
- 4 column crops per plate
- Deterministic filename-based navigation
- No server requirement
- No external dependencies

The viewer is implemented using static HTML, JavaScript, and CSS.
All navigation is driven by fixed numeric plate indexing (001–088).

USAGE
-----
1. Unzip TIRONIAN_VIEWER_v1.zip.
2. Open index.html in a web browser.
3. Use the navigation controls to move between plates.
4. Use the column buttons to view individual column crops.

The viewer runs locally and does not require internet access.

STRUCTURE
---------
The directory layout is:

TIRONIAN_VIEWER/
    index.html
    assets/
        viewer.js
        viewer.css
    images/
        nal442/
            plates/
                001/
                ...
                088/

Each plate directory contains:
- PLATE-XXX.JPEG
- PLATE-XXXcol1pos.JPEG
- PLATE-XXXcol2pos.JPEG
- PLATE-XXXcol3pos.JPEG
- PLATE-XXXcol4pos.JPEG

ASSUMPTIONS
-----------
This release assumes a complete and intact plate set
numbered 001 through 088.

The viewer does not:
- Perform textual normalization
- Display POS data
- Interpret Tironian signs
- Modify or analyze images

It is a deterministic image navigation surface only.

INTEGRITY
---------
SHA256 checksum for this release archive:

51d9277d6adbc0464544a39f22f9abacde6c84770e59fa385a062b5fc45704d3  TIRONIAN_VIEWER_v1.zip

Verify using:
    sha256sum -c TIRONIAN_VIEWER_v1.sha256

END OF FILE
