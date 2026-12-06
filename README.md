# Tero

Fusion CAD, its STL exports, and a small OpenFOAM CFD runner.

<p align="center">
  <img src="images/tero-front.png" alt="Tero toolhead front view" height="340">
  <img src="images/tero-side.png" alt="Tero toolhead side view" height="340">
  <img src="images/tero-three-quarter.png" alt="Tero toolhead three-quarter view" height="340">
</p>

| Folder | Contents |
| --- | --- |
| `cad/` | Native Fusion source, `toolhead.f3d`. |
| `exports/stl/` | Shared ducts, plus `monolith/` and `voron/` core and clip sets. See [Printing and machining](#printing-and-machining) before printing. |
| `exports/cfd/` | Finished CFD boundary STLs for each duct variant. |
| `scripts/` | STL export command, Fusion add-in and CFD command. |
| `cfd/` | One container, mesh/solver settings, heatmap renderer, optional viewer and OpenFOAM dictionaries. |
| `profiles/` | Fan curves; `ws9290` is the current profile. |
| `config/` | Example resource limits to copy and configure locally. |
| `docs/` | CFD assumptions, dependencies and adaptation guide. |
| `images/` | CAD views and an example CFD airflow slice. |

## Printing and machining

**Mill the core and duct before assembly if you print the supplied STLs as-is.**
The files in `exports/stl/` include 0.5 mm of extra material on these mating
surfaces. Mill each surface back to the finished face shown in Fusion with
its stock feature suppressed.

| Part | Where to remove 0.5 mm | Fusion stock feature |
| --- | --- | --- |
| Monolith or Voron core | CHUBE hotend mounting face | `CHUBE 0.5 mm` |
| Monolith or Voron core | Rear faces that mate with the MGN12 carriage | `MGN12 0.5 mm` |
| Large- or small-inlet duct | Beacon mounting pads on the underside | `Beacon large inlet 0.5 mm` or `Beacon small inlet 0.5 mm` |

The clips have no milling allowance. Tap the 2.4 mm threaded pilot holes for
M3 hardware before assembly.

For a PLA fit check without milling, open `cad/toolhead.f3d` in Fusion.
Find the matching `MILLING STOCK` features marked `suppress for PLA` in the
timeline. The Voron core's features also start with `VORON STUDY`. Suppress
the stock features for the parts you want to print, then export those bodies
directly with **Save as Mesh**. The repository exporter enables the stock
features when it generates manufacturing STLs.

## Export STLs

Requires Fusion on macOS or Windows and Python 3. No host Python packages are
needed; a virtual environment is optional.

The native Fusion file is stored with Git LFS. Install Git LFS before cloning;
for an existing clone, run `git lfs install` and `git lfs pull` to fetch it.

Keep `cad/toolhead.f3d` as the saved native source. Register
`scripts/fusion/TeroExport/` in Fusion's Scripts and Add-Ins dialog and run
**TeroExport**. Leave Fusion open, with no command dialog active, then run:

```sh
python3 scripts/export_stls.py
python3 scripts/export_stls.py --check
```

The command opens a frozen copy of the **repository file**, exports the complete
STL set and closes the temporary document. It does not use or save a cloud design.
STL tessellation uses Fusion's default Save as Mesh settings. The complete set
contains six manufacturing files and six CFD boundary files:

```text
exports/stl/
├── duct-large.stl
├── duct-small.stl
├── monolith/
│   ├── core.stl
│   └── clips-both.stl
└── voron/
    ├── core.stl
    └── clips-both.stl
```

Each `clips-both.stl` contains that variant’s two clips at their installed
positions. The Voron set is a prototype with front and rear core teeth and flat
clips; physical belt fit and retention still need testing.
Use `--pilot-diameter 2.4` to change the manufacturing pilot diameter.

The native CAD's `CFD/common` and duct variant own simulation membership.
The exporter subtracts their `solids` from `domain/domain` and separates the
resulting triangles into walls, the CAD's `reference/inlet`, and the surrounding
farfield. Simulation simplifications remain in CAD. For rebuilt designs, the
exporter also prepares temporary duct/CFD geometry for tessellation, closes only
bounded mesh seams within 0.001 mm, and rejects unresolved mesh defects. Native
CAD remains unchanged. Manufacturing parts and stock controls use explicit CAD
role and variant attributes. Both tagged core/clip variants and all six stock
controls must be present; an older archive is rejected rather than exporting
one variant under both names. The shared ducts are exported only once.

The CFD boundary files still describe the existing CAD-owned simulation
assembly. Adding the Voron manufacturing set does not create a Voron CFD
assembly or validate its airflow.

`exports/manifest.json` contains only source, script and STL hashes for the
synchronization check; detailed mesh checks remain in the export job. There is
no STEP translation. To check staged files, use `--check --staged`; optionally
enable the included hook with `git config core.hooksPath .githooks`.

## Run CFD

Requires Python 3 and Docker. Fusion, the F3D file and the export manifest are
not required on the CFD machine. No host Python packages or geometry container
are needed.

```sh
cp config/resources.example.json config/resources.local.json
# Edit the local CPU, memory and timeout limits.
python3 scripts/run_cfd.py --build
python3 scripts/run_cfd.py --duct large --profile ws9290 --iterations 100
```

For another geometry, provide a folder with `walls.stl`, `inlet.stl` and
`farfield.stl`, all in **millimeters**:

```sh
python3 scripts/run_cfd.py --stls /path/to/boundary-stls --profile ws9290
```

These are the complete fluid boundary: solid walls, a planar fan inlet and open
ambient boundaries. Together they should enclose the air being simulated. An
unlabelled part STL alone cannot specify where the fan and open boundaries are.
The mesh and solver use these named boundaries without CAD component names.
By default the runner places the mesh seed just inside the inlet along its
inward normal; `mesh.location_mm` in the settings can override that point.

Adjust mesh sizes, air properties, iteration limit, write interval and residual
threshold in `cfd/settings.json`, or pass another file with `--settings`.
Set `view.nozzle_tip_mm` to the nozzle tip's CAD coordinates for the front-view
heatmap; Tero uses `[0, -3, 0]` mm. The runner requires this setting, including
for mesh-only runs, but it affects the picture rather than the flow calculation.
`--mesh-only` stops before solving. Resource limits are independent of mesh and
physics settings. Each invocation creates a new folder under `results/`.

Each completed solve also generates `front-slice.png`: a front-view airspeed
heatmap through the configured nozzle centre. Rendering runs inside the same
container; no local ParaView or host Python packages are required. Rebuild the
image after updating `cfd/Dockerfile`.

The final message lists the heatmap, `results.json` with flow and residuals,
the OpenFOAM case, frozen run settings and diagnostic logs. To regenerate the
heatmap from an existing run without solving again:

```sh
python3 scripts/run_cfd.py --render results/RUN_DIRECTORY
```

For an automatically configured
view of the latest timestep, with transparent walls and velocity-colored streamlines, install ParaView locally and run:

```sh
python3 scripts/run_cfd.py --view results/RUN_DIRECTORY
```

The first opening prepares cached streamlines, `view.pvsm` and a preview PNG.
Subsequent openings reuse that view while the result is unchanged. This optional
viewer uses ParaView's bundled Python packages; it adds no CFD-container or host
venv requirements. The `.foam` file opens raw fields; `.pvsm` stores a prepared
presentation of those same results.

Surface warnings remain in `surface-check.log`; the runner requires
one fluid region, positive cell volumes and the expected boundary patches before
solving. Read `check-mesh.log` for additional mesh-quality warnings.

This is steady, isothermal airflow with a fan-pressure curve and k–omega SST.
A short run checks the workflow; useful results require adequate mesh resolution
and convergence. It does not predict cooling temperatures.

See [CFD inputs, assumptions and adapting another CPAP toolhead](docs/adapting-toolhead.md)
for the complete input contract, remaining design coupling and porting procedure.

### Example airflow slice

<img src="images/cfd-front-y-minus-3.png" alt="Front-view airspeed slice through the nozzle centre at CAD Y = minus 3 mm" width="700">

Large duct, `ws9290`, iteration 1800: airspeed through the nozzle centre at
CAD Y = −3 mm. This example had not reached residual convergence.

## License

See [LICENSE.md](LICENSE.md) for CAD/data and software licenses.
