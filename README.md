# The RCSR Explorer

**Live app:** https://crystalsymmetry.github.io/rcsr/

An interactive 3D companion to the [Reticular Chemistry Structure Resource (RCSR)](http://rcsr.net), made for teaching and for anyone working with framework materials such as metal–organic frameworks (MOFs).

## Features

- A curated selection of 251 nets (225 three-dimensional nets, 26 plane nets), chosen for their relevance to MOF chemistry
- Four views of every net: **Net**, **Augmented**, **Tiling** (natural tiling, tiles can be hidden and shown) and **Shells** (coordination shells, also animated)
- Key data for every net: symmetry, transitivity, coordination sequences, point symbols, td10, dual net, a link to the RCSR entry
- Example MOFs with references and CSD refcodes
- **Compare** two nets side by side, and a **Quiz** to practise recognising nets
- **Save image**: export any view as a high-resolution PNG (2×/4×, optional transparent background)

## Data

Net embeddings and symbols come from the RCSR (as distributed with PORMAKE), natural tilings from the RCSR tiling data in Systre/Gavrog (O. Delgado-Friedrichs). Augmented nets are taken from the RCSR where available and otherwise computed for this app. Coordination sequences, point symbols, td10 and transitivities were recomputed. Only symbols that appear in the RCSR are used; the RCSR remains the authoritative source. More details: [About](https://crystalsymmetry.github.io/rcsr/about.html).

The app is a single HTML file plus `nets.json`, without any external requests: [three.js](https://threejs.org/) r160 (MIT licence, minified, `vendor/`) and the IBM Plex fonts (SIL Open Font License, `fonts/`) are served from this repository. No cookies, no tracking – see [Legal notice & privacy](https://crystalsymmetry.github.io/rcsr/legal.html).

The Explorer is an independent teaching resource and not an official product of the RCSR. Corrections and suggestions are very welcome – please open an issue.

Developed by Frank Hoffmann (University of Hamburg), together with Claude (Anthropic).
