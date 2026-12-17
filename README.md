<img src="site/assets/heritace-logo.png" alt="HeriTACE" height="60">&emsp;<img src="site/assets/eu-funded.png" alt="Funded by the European Union" height="52">

# HeriTACE Visibility Tool

**Open the tool: https://heritace.github.io/visibility-tool/**

How visible are the facades and roofs of a historic neighbourhood from its streets and squares? The tool computes
this from a 3D city model, so that energy retrofits (solar panels, external insulation, new cladding, new windows)
can be weighed against what people actually see. It is the proof of concept of heriTACE deliverable D5.6,
*Visualisation model to assess the visual impact of energy retrofitting solutions on the building heritage value*
(Task 5.3.1).

The tool runs entirely in the web browser. It needs no installation or account, and the 3D model never leaves the
user's computer, which matters for municipal models that may not be shared.

## What it does

The tool works in six steps, one tab each:

1. **Model**: open a 3D mesh (OBJ, STL, PLY or DXF, in metres) or start with the built-in demo neighbourhood. The
   surfaces are sorted into facades, roofs, public space and inaccessible surfaces; the user can correct them.
2. **Points**: observation points are laid on the public ground, inside a circle or polygons the user draws, at eye
   height.
3. **Field**: from every point, sight lines are traced to every facade and roof cell within the visibility distance.
   For each cell, the tool counts from how many points it is seen, how far away and at which angle.
4. **Scores**: four visibility scores per cell, part and building, each between 0 and 1: binary (seen or not),
   weighted by viewing angle, weighted by distance, or both. The model is coloured from blue (low) to red (high).
5. **Retrofit**: assign an intervention and a heritage significance weight to a part. The visual impact score is
   the visibility score times that weight.
6. **Export**: building scores, retrofit register and per-surface scores (CSV), a full report with all parameters
   (JSON), the map (PNG) and a coloured mesh (PLY).

The **Methodology** button in the tool gives the equations and the assumptions. D5.6 describes the method, the
verification and an application to the Bakklandet neighbourhood in Trondheim.

## Limitations

- The scores measure geometric exposure, not how people perceive a building or whether a retrofit is acceptable.
  They rank and compare options within one analysis.
- The heritage significance weights are entered by the user.
- Surfaces are opaque; vegetation and glazing are not modelled. Small elements such as windows are not resolved
  separately. Results depend on the 3D model and on the analysis area chosen.

## How it was made

The tool was developed by SINTEF in Task 5.3.1 with the assistance of a generative AI model (Claude, Anthropic),
which wrote and tested the code. The authors defined the method and scope, prepared the input data, directed and
reviewed the work and checked the results (see D5.6, which also describes the automated tests).

Changes for publication on this site: the HeriTACE logo and the EU emblem with the funding statement were added; the fonts are the open HeriTACE fonts (Poppins, Nunito Sans) served from this site
instead of from a font service; the export file names start with `heritace_`. The git history holds the file as
received.

## Cite and licence

Cite the tool with its Zenodo DOI [10.5281/zenodo.25322585](https://doi.org/10.5281/zenodo.25322585), which
represents all versions and always resolves to the latest one. Each release also has its own DOI (v1.0.0, the
version of the D5.6 submission: [10.5281/zenodo.25322586](https://doi.org/10.5281/zenodo.25322586)).
`CITATION.cff` holds the citation metadata.

Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0), see `LICENSE`: you may share and adapt
it for any purpose, with credit to the authors and a link to the licence.

The fonts in `site/assets` are under the SIL Open Font License (see the `-OFL.txt` files there).

## Funding

Funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Research Executive Agency. Neither the European Union nor the granting authority can be held responsible for them. Grant Agreement n°101138672.

## Maintaining

`site/index.html` is the tool; there is no build step. Every push to `main` publishes the `site` folder on GitHub
Pages (`.github/workflows/pages.yml`). Every GitHub release is archived on Zenodo with its own DOI, through the
GitHub integration only: never also upload it by hand on zenodo.org, which would create a second record with
another DOI. Before a release, complete the authors (and ORCIDs) and raise `version` in `CITATION.cff` and
`.zenodo.json`. The logo and the emblem come from the HeriTACE visual identity (D7.2) and must not be modified.
