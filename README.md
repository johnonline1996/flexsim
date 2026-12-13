<h1 align="center">Flexsim - 3D Discrete-Event Simulation Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0969da?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Flexsim - discrete-event simulation, 3D process modeling, throughput analysis, layout testing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Flexsim on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 One-Click Setup</h2>

<p align="center">
  <a href="https://johnonline1996.github.io/flexsim/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Flexsim

Flexsim is a Windows application from FlexSim Software Products for building 3D discrete-event simulation models of manufacturing, logistics, and service operations. Engineers use it to test facility layouts, staffing plans, and process flows before committing capital to a physical design.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable, 1 GB VRAM | Dedicated GPU, 4 GB VRAM |
| Storage | 5 GB free disk space | SSD with 20 GB free |
| Model scale | Under 500 objects per model | 64-bit license for large object counts |

## Recipes

### Recipe 1: Build a basic source-to-sink flow

Get a working three-object model running before adding detail.

1. Drag a **Source**, a **Processor**, and a **Sink** from the Library onto the 3D view.
2. Hold **A** and click the Source then the Processor, then repeat from Processor to Sink to draw the connections.
3. Double-click the Source, set **Inter-Arrival Time** to a distribution, and click **OK**.
4. Press **Reset**, then **Run**, and watch tokens move through the model.

**Gotcha:** Connections created with the **A** key attach the wrong port if you click the object body instead of its connection stub, so zoom in before linking.

### Recipe 2: Import a CAD layout as a backdrop

Align your model geometry with the real floor plan.

1. Open **File > Import > CAD** (or drag a `.dwg`/`.obj` file onto the view).
2. In the import dialog, set the units to match your drawing and confirm the scale.
3. Place the imported mesh on a separate layer via **View > Layers** so you can toggle it.
4. Use **View > Grid** and the measure tool to verify object positions against the drawing.

**Gotcha:** CAD files often arrive in millimeters, so an unscaled import will place objects thousands of units apart.

### Recipe 3: Set up an experimental run for throughput

Compare scenarios without manually editing the model each time.

1. Open **Experimenter** from the **Statistics** menu.
2. Add your performance measure, such as output per hour, under **Performance Measures**.
3. Define two or more **Scenarios** and change one variable per scenario, like processor count.
4. Set replications and warmup time, then click **Run** and review the results table.

**Gotcha:** Without a warmup period, startup transients skew throughput numbers, especially in models with long fill times.

### Recipe 4: Add a global table for arrival data

Drive arrivals from a spreadsheet instead of a fixed distribution.

1. Open **Tools > Global Table** and create a new table with a time and quantity column.
2. Paste your data from Excel or use **Table > Import** for a `.csv` file.
3. In the Source's **Arrival Style**, choose **Arrival Schedule** and point it to the table.
4. Reset and run to confirm the arrivals match your data rows.

**Gotcha:** Global table rows are read by index, so deleting a middle row shifts every later arrival silently.
​
### Recipe 5: Export statistics to Excel

Pull run results into a workbook for reporting.

1. Run your model to completion, then open **Statistics > Report**.
2. Select the objects and metrics you want, then click **Export**.
3. Choose `.xlsx` as the format and pick a destination folder.
4. Open the workbook and verify that summary and state columns landed in the expected sheets.

**Gotcha:** The report exports the current run only, so re-run or use the Experimenter if you need averaged results across replications.

### Recipe 6: Package a model for a colleague

Share a self-contained model file with no missing dependencies.

1. Open **File > Save As** and pick the `.fsm` model format.
2. Use **File > Package Model** to bundle referenced tables, images, and CAD files.
3. Verify no external paths are flagged in the packaging dialog.
4. Send the packaged file and have the recipient open it on a matching Flexsim version.

**Gotcha:** A model saved in a newer Flexsim build will not open in an older install, so confirm versions before sharing.

## FAQ

### How do I change the 3D view to a top-down layout view?

Use the view buttons in the lower-right corner of the 3D window or the **View > Camera** menu to switch to orthographic top, front, or side projections.

### Where does Flexsim store the license file?

License information is managed through the FlexSim License Manager, which reads the license from the configured server or local file path set during activation.

### Can I run a model without the 3D graphics?
​
Yes, use the **Execute** or headless run option for batch Experimenter runs, which skips rendering and speeds up large replication sets.
​
### How do I reset a model to its starting state between runs?

Press **Reset** on the toolbar or call the reset command from the script console. Reset reinitializes object states, statistics, and the event calendar.

## Notes

Flexsim is a trademark of FlexSim Software Products, Inc. This page is an independent guide and is not affiliated with or endorsed by the vendor. Feature names, menus, and file formats reflect the Windows desktop release and may change between versions.

<!-- m:634711bd0c -->

