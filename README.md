<h1 align="center">Slb Techlog - Petrophysical Well Log Analysis for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7e57c2?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Slb Techlog - well log interpretation, core data analysis, petrophysics software, production data</i></p>

<p align="center"><img src="./assets/cover.png" alt="Slb Techlog on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Download and Install</h2>

<p align="center">
  <a href="https://easthill33.github.io/slb-techlog/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Slb Techlog

Slb Techlog is a Windows desktop application from SLB for loading well logs, core measurements, and production data into a single project. Petrophysicists and geologists use it to build interpretation workflows, run petrophysical calculations, and produce log plots from raw field data.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | 4-core 2.5 GHz | 8-core 3.0 GHz or higher |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable | Dedicated GPU with 4 GB VRAM |
| Storage | 10 GB free | 50 GB SSD free |
| Project data | Local drive access | Network license server reachable |

## Recipes

### Recipe 1: Load a LAS well log into a project

Import a standard LAS file so curves are available for interpretation.
​
1. Open your project and choose File > Import > Well Log (LAS).
2. Browse to the .las file and select the well it belongs to.
3. Map each LAS curve to the matching Techlog curve template in the import dialog.
4. Confirm the depth range and units, then click Import.

**Gotcha:** LAS files missing a STRT/STOP block may import with an inverted depth range, so check the header before importing.

### Recipe 2: Build a quick-look petrophysical interpretation

Produce a first-pass volume of shale, porosity, and water saturation.

1. Open the Well toolbar and select the curves you want in the interpretation dataset.
2. Run the Shale Volume module and pick the gamma ray or spectral GR method.
3. Run the Porosity module, choosing the density and neutron curves.
4. Apply the Water Saturation module with the Archie or Simandoux parameters.

**Gotcha:** Mixing curves from different runs or logging companies without depth shifting first will distort every computed result.

### Recipe 3: Depth shift one curve against another

Align curves recorded on different passes so they line up before calculation.

1. Select the well and open the Depth Shift tool from the Curve menu.
2. Choose the reference curve and the curve to shift.
3. Pick two or more control points on a correlation panel.
4. Apply the shift and save it as a new curve version.

**Gotcha:** Applying a shift overwrites the working curve unless you save it under a new name, so keep the original.

### Recipe 4: Import core data and match it to logs

Bring core plug measurements into the project and correlate them to depth.
​
1. Use File > Import > Core Data and select the CSV or core database file.
2. Assign columns to depth, porosity, permeability, and grain density.
3. Set the depth reference (measured depth or true vertical depth) to match the well.
4. Display core points on the log plot and adjust the depth match if needed.

**Gotcha:** Core depths are often in a different reference than log depths, so verify the datum before overlaying.

### Recipe 5: Create and export a composite log plot

Assemble a multi-track log plot with curves, core points, and lithology.

1. Open the Plot editor and create a new composite layout.
2. Add tracks for GR, resistivity, density-neutron, and a lithology column.
3. Drag the curves and core data into the matching tracks.
4. Set the depth scale and export as PDF or image from the Plot menu.

**Gotcha:** Tracks built with different depth scales will not align, so set the depth axis once at the layout level.

### Recipe 6: Load production data alongside well logs

Attach production history to a well for combined log and production review.

1. Open File > Import > Production Data and select the production file.
2. Map the date, oil, gas, and water rate columns.
3. Set the production depth or interval reference for the well.
4. Add the production plot to the well's dataset for side-by-side review.
​
**Gotcha:** Production rates reported per day versus per month will look wildly different, so confirm the units in the source file.

## FAQ

### How do I share a Techlog project with a colleague?

Package the project using the built-in export or archive option, then send the archive along with any external data files. Confirm both machines use the same Techlog version, since project formats can change between releases.

### Which curve templates does Techlog ship with?

Techlog includes templates for common logging suites and service company curve naming. You can also build custom templates and map LAS curves to them during import.

### Can I run Techlog calculations in batch?

Yes. The Python and Techlog command interfaces let you script modules across multiple wells. Test scripts on one well before running them across a full project.

### How do I recover a project that failed to open?

Check that the project data folder and license server are reachable, then try opening a backup copy. Project logs in the application data folder usually record the cause of a failed open.

## Notes

Slb Techlog and SLB are trademarks of Schlumberger or its affiliates. This page describes the Windows desktop application and its common workflows. Feature names and module behavior depend on the licensed version and installed modules.

<!-- m:e6a949aa77 -->

