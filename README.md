<h1 align="center">Topcon Magnet Field - Field Data Collection and Survey Calculations for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6f42c1?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Topcon Magnet Field - GNSS survey software, total station data, leveling workflows, field calculations</i></p>

<p align="center"><img src="./assets/cover.png" alt="Topcon Magnet Field on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Start the Installer</h2>

<p align="center">
  <a href="https://chengpereira17.github.io/topcon-magnet-field/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Topcon Magnet Field

Topcon Magnet Field is survey field software from Topcon Positioning Systems that runs on Windows and controller hardware. It collects GNSS, total station, and leveling observations, then runs coordinate geometry, stakeout, and adjustment calculations directly in the field before data moves to Magnet Office.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU / Network | Integrated graphics, no dedicated GPU needed | Dedicated GPU for 3D view, Wi-Fi for data sync |
| Storage | 2 GB free space | 10 GB free space on SSD |
| Product-specific | Serial or Bluetooth port for total station link | Bluetooth 4.0 and USB-C for GNSS receiver connection |

## Recipes

### Recipe 1: Create a job and set the coordinate system

Start a clean job with the right projection before any observation is stored.

1. Open **Job > New Job**, enter a job name, and choose the folder for the project.
2. In the new job dialog, open the **Coordinate System** tab and pick the projection, datum, and geoid model for the site.
3. Set the units for distance, angle, and temperature, then confirm with **OK**.
4. Verify the active job name in the title bar before collecting anything.

**Gotcha:** Changing the coordinate system after points exist does not reproject stored coordinates, so set it at job creation.
​
### Recipe 2: Connect a GNSS receiver over Bluetooth

Pair the receiver so corrections and fixes stream into the active job.

1. Open **Instrument > GNSS > Connect** and select the receiver model from the device list.
2. Choose **Bluetooth**, tap **Search**, and select the receiver serial number when it appears.
3. Enter the NTRIP or radio correction settings under **GNSS > Corrections** and apply them.
4. Watch the status bar for a fixed solution before recording any point.

**Gotcha:** A float solution will still store points, so check the fix indicator and PDOP rather than trusting the recorded point count.

### Recipe 3: Stake out a point from the coordinate list

Guide the rod to a design coordinate and record the as-staked position.

1. Open **Survey > Stakeout > Points** and select the target point from the job or a linked CSV.
2. Choose the display mode (cut/fill, delta, or graphical) and confirm the antenna height.
3. Move to the target until the cut/fill readings are within tolerance.
4. Tap **Store** to record the as-staked point with its offset values.

**Gotcha:** Stakeout uses the antenna height from the current GNSS setup, so re-enter it after swapping rods.

### Recipe 4: Import a CSV point file into a job

Bring design or as-built coordinates in without hand entry.

1. Open **Job > Import** and select **CSV / TXT** as the source format.
2. Map the columns for point name, northing, easting, elevation, and code, then set the delimiter.
3. Assign imported points to a layer or code group so they stay filterable.
4. Review the import summary and check a sample point against the source file.

**Gotcha:** Coordinate order in CSV files varies by vendor, so confirm northing/easting order before importing or every point lands mirrored.

### Recipe 5: Run a resection with a total station

Occupy an unknown station and derive its coordinates from known points.
​
1. Open **Survey > Total Station > Resection** and select two or more known control points.
2. Enter the instrument height and target height for each observed point.
3. Shoot each control point in order and review the residuals in the results panel.
4. Accept the computed station to apply the coordinates and orientation to the setup.

**Gotcha:** Resection with only two points has no redundancy, so add a third known point whenever the geometry allows.

### Recipe 6: Reduce a leveling run and check closure

Record foresights and backsights, then evaluate misclosure before leaving the site.

1. Open **Survey > Leveling**, name the run, and enter the starting benchmark elevation.
2. Enter each backsight and foresight reading in turn, adding turning points as needed.
3. Open the **Closure** panel to compare computed misclosure against the allowed tolerance.
4. Export the run to the job or to a report file if closure passes.

**Gotcha:** A leveling run stored without a closing benchmark gives no misclosure check, so loop back or close on a second known point.

## FAQ
​
### How do I transfer a finished job to Magnet Office?

Use **Job > Export** to write the job in a Magnet-compatible format, then open the file in Magnet Office or sync through your project folder. Keep the raw observation file alongside any exported coordinate list.

### Can Magnet Field control third-party total stations?

Connection profiles exist for many instruments beyond Topcon hardware. Check the instrument list under **Instrument > Total Station > Connect** for the model and firmware version you plan to use.

### What file formats can I export from a job?

Jobs export to CSV, DXF, LandXML, and native Magnet formats depending on the module. Choose the format at export time because some formats drop codes or layers.

### Why does my GNSS point show a wrong elevation?

Most elevation errors come from an unset geoid model or a mismatched antenna height. Check the coordinate system's geoid selection and the GNSS antenna configuration before collecting more points.

## Notes

Topcon and Magnet are trademarks of Topcon Positioning Systems, Inc. Magnet Field is commercial survey software licensed by Topcon. Feature names, menus, and hardware support described here follow the Windows release and may differ across versions and controller builds.

<!-- m:f4361c0a0b -->
