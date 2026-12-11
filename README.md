# AIP-Scope 1.0

**An integrated Windows workspace for mass-spectrometry data assessment, DIA-PASEF isolation-window evaluation, and precursor re-identification.**

[Download for Windows](https://github.com/BUAA-LiuLab/AIP-Scope/releases/latest/download/AIP-Scope_Setup_v1.0.exe) · [Latest release](https://github.com/BUAA-LiuLab/AIP-Scope/releases/latest) · [User guide (PDF)](AIP-Scope_User_Guide.pdf) · [Editable guide (PPTX)](AIP-Scope_User_Guide.pptx) · [Report an issue](https://github.com/BUAA-LiuLab/AIP-Scope/issues)

AIP-Scope brings **AIP-MSRefine**, **AIP-WES**, and **AIP-reID** into one desktop workspace. Users can launch each module, inspect analysis outputs, and optionally ask questions about selected results through a configured model service.

This repository is intended for distributing the packaged Windows applications and user documentation. This README describes how to use the software; no development environment or source build is required.

## Modules

| Module | Purpose | Main inputs | Main outputs |
| --- | --- | --- | --- |
| **AIP-MSRefine** | Assess acquisition and identification quality with metrics, tables, and diagnostic figures. | Bruker DIA-PASEF `.d` data and a matching Spectronaut or DIA-NN TSV export. | `manifest.json`, metrics, figures, tables, and an HTML report. |
| **AIP-WES** | Evaluate isolation-window coverage and load distribution; generate a candidate scheme using the current reference-calibrated workflow. | Bruker DIA-PASEF `.d` data and a matching identification report. | `result.json`, comparison figures, metrics, and exportable window settings. |
| **AIP-reID** | Generate a predicted library, filter candidates using a fresh first-pass search and a frozen Transformer, and perform a final DIA-NN search. | One Bruker `.d` acquisition, a protein FASTA database, and an external DIA-NN installation. | `result.json`, first-pass and final identification reports, CSV/HTML summaries, and execution records. |

### Versions described in this README

| Component | Interface | Analysis Core |
| --- | --- | --- |
| AIP-Scope | 1.4.2 | — |
| AIP-MSRefine | 0.1.3 | 0.1.2 |
| AIP-WES | 0.5.8 | 0.5.1-ref2 |
| AIP-reID | 0.2.4 | 0.2.5 |

Check the release notes for the versions included in the package you download.

## System requirements

- **Windows x64.** Windows 10 or 11 is recommended. The launcher uses .NET Framework 4.5 or later.
- **The complete installed application folder.** The packaged modules include their Python and scientific runtimes; a separate Python installation is not required.
- **Writable local storage with sufficient free space.** RAW extraction, spectral-library prediction, and searches create intermediate files. Storage and memory requirements depend on the dataset.
- **For new AIP-reID searches:** a complete **DIA-NN 2.0 or newer** installation, including its required vendor dependencies. Obtain DIA-NN from its [official project](https://github.com/vdemichev/DiaNN). Select `diann.exe` in AIP-reID; keep the installation's `timsdata.dll` and contaminant FASTA available.
- **For GPU inference:** a compatible NVIDIA GPU and driver. CPU inference is also supported; select the device in AIP-reID settings.
- **For optional Results Q&A:** internet access to the default or custom model service.

The current desktop data workflows support Bruker DIA-PASEF acquisitions. AIP-WES requires a fixed, repeating window scheme. Check the module instructions before using other acquisition types or report formats.

## Download and install

1. Download the [Windows installer](https://github.com/BUAA-LiuLab/AIP-Scope/releases/latest/download/AIP-Scope_Setup_v1.0.exe).
2. You can verify the installer with [SHA256SUMS.txt](https://github.com/BUAA-LiuLab/AIP-Scope/releases/latest/download/SHA256SUMS.txt) before running it.
3. Follow the setup wizard. The default per-user location is `%LOCALAPPDATA%\Programs\AIP-Scope`; administrator privileges are not required. Setup creates a Start Menu entry; optionally select a desktop shortcut.
4. Launch **AIP-Scope** from the Start Menu or desktop shortcut. Select **Launch module** to open AIP-MSRefine, AIP-WES, or AIP-reID.
5. To remove the program, use Windows **Settings → Apps → Installed apps → AIP-Scope → Uninstall**, or the bundled uninstaller. Keep your analysis data and results in a separate working directory.

Installation includes all three modules and the required CPU/GPU runtime resources. A separate Python installation is not required. AIP-reID searches require a separate complete DIA-NN 2.0 or newer installation. Keep the installed module folders, models, profiles and runtime files together.

### Demo data

Open the [temporary iProX demo download](https://www.iprox.cn/page/SSV024.html;url=1796989878956lsDR) and enter password **`DaBX`**. Download and extract all three archives. Each archive contains one module demo.

- `01_AIP-MSRefine.zip` contains the MSRefine example, including RAW data and identification results.
- `02_AIP-WES.zip` contains the WES example, including RAW data and identification results.
- `03_AIP-reID.zip` contains the reID example, including RAW data and FASTA.

Each archive includes parameters and example outputs.

The updated user guide begins each module workflow with its corresponding demo. Extract the complete demo folders, keep their original data, identification results, parameters and example outputs together, and update local paths after loading a parameter file. The reID demo uses RAW data and FASTA input; it does not require a pre-existing identification report.

The relevant installed layout is:

```text
AIP-Scope/
  AIP-Scope.exe
  docs/
    AIP-Scope_User_Guide.pdf
    AIP-Scope_User_Guide.pptx
  modules/
    AIP-MSRefine/
    AIP-WES/
    AIP-reID/
```

Closing the launcher does not stop analyses already running in module windows.

## Run an analysis

All three modules start with default analysis settings. Import a saved parameter file explicitly to restore a previous configuration. AIP-reID remembers the external `diann.exe` path independently until it is replaced.

Use a new output directory for each analysis. Keep Bruker `.d` folders intact, including `analysis.tdf`, `analysis.tdf_bin`, and acquisition metadata. If input files have moved, update their paths in the interface before running.

### AIP-MSRefine

1. Select one or more supported `.d` folders in **Configuration**.
2. Choose the identification-report format and the matching TSV export. For Spectronaut, use the same Normal Report schema as MSCohort. Select the columns in Appendix A of the user guide and save the preview with **Export Report…** as a tab-separated report.
3. Set a new output directory and validate the inputs.
4. Start the analysis and follow the execution log on **Run / Output**.
5. Inspect metrics, tables, and figures on **Results**. Use **Open artifact** to view an original output externally.

Reports must contain the fields required by the selected parser. A minimal quantification table is insufficient; the current MSRefine interface does not accept a DIA-NN Parquet report as its identification input.

### AIP-WES

1. Select the RAW `.d` acquisition and its identification report.
2. Use **Check report** to inspect the report. The program matches the report run to the RAW basename automatically.
3. Choose **Evaluate current windows only** or **Evaluation and optimization**, then set a new output directory.
4. Select **Run analysis**.
5. Compare the current and candidate schemes in **Results**, and export the selected isolation-window settings when needed.

In Core 0.5.1-ref2, the optimization option uses a bundled S3 reference profile after fitting the current data. The exported window table must be reviewed in the instrument software; it is not a complete acquisition method.

### AIP-reID

1. On **Data**, select one RAW `.d` acquisition and the protein FASTA database.
2. On **External Software**, select the full path to **`diann.exe`** from the DIA-NN 2.0 or newer installation.
3. On **Setting**, choose a new output directory, thread count, inference device, and search parameters.
4. Review **Summary**, validate the inputs, and start the search.
5. Follow the stages on **Output**. On completion, **Results** displays the first-pass and final counts and provides access to the saved reports.

Default search settings are:

| Parameter | Default |
| --- | --- |
| Peptide length | 7–30 amino acids |
| Precursor charge | 1–4 |
| Precursor m/z | 300–1800 |
| Fragment m/z | 200–1800 |
| Final precursor FDR threshold | 0.01 (1%) |

The first-pass report threshold of 0.5 and candidate-selection threshold of 0.2 are intermediate search settings; they are distinct from the final identification threshold. Use a short output path, such as `C:\AIP_runs\reID_001`, because DIA-NN creates nested intermediate-file paths.

## Open existing results

Saved analyses can be inspected without starting a new run.

| Module | Action | File to select |
| --- | --- | --- |
| AIP-MSRefine | **Results → Load manifest** | The output folder's `manifest.json` |
| AIP-WES | **Results → Load result.json** | The output folder's `result.json` |
| AIP-reID | **Results → Load result** | The output folder's normalized `result.json` |

Keep each result file with its companion figures, tables, reports, and subfolders. For reID, use the normalized `result.json` to load the interface. RAW acquisitions, FASTA databases, and example datasets are separate from the program download unless a release explicitly includes them.

## Optional Results Q&A

1. Open **Agent / Results Q&A**. A fresh profile selects **Default API** and displays `AIP-Scope-Default`. To use your own model, choose **Model settings → Custom API** and enter your API base URL, model ID, and API key. Use **Test connection** and **Save profile**.
2. Load a result on the corresponding module card.
3. Select **Include in answers** for the results you want to discuss.
4. Ask a question and inspect the selected evidence and source references.

For example: “What are the first-pass and final reID precursor counts?” or “How do the current and candidate WES window metrics compare?”

The configured service receives selected summary facts and conversation text. RAW files, identification tables, libraries, and images are not uploaded by this feature. The Agent explains recorded outputs; it does not start analyses or modify results. Source citations and exported chat receipts support review of its answers.

## Interpreting results

- **MSRefine:** quality scores summarize diagnostic metrics; they are not FDR estimates or additional identifications.
- **WES:** candidate-window scores describe the fitted distribution and modeled coverage/load. A better score alone does not demonstrate an experimental identification gain. Review the recorded fit diagnostics.
- **reID:** precursor and peptide counts use the selected precursor FDR threshold. Protein-group counts additionally require `PG.Q.Value <= 0.01`; separately labelled precursor counts apply this additional filter too. A net count increase is not the number of uniquely recovered precursors.
- **Version and protocol matter:** saved results retain the version that produced them. The current desktop reID route uses one fresh first-pass search and differs from the frozen workflow used for the manuscript figures. Exact reproduction of those figures is not established by the current desktop release; a completed desktop run should be interpreted using its own inputs, parameters, and recorded results.

## Documentation and troubleshooting

The [User guide (PDF)](https://github.com/BUAA-LiuLab/AIP-Scope/blob/main/AIP-Scope_User_Guide.pdf) provides illustrated usage instructions. Consult the release notes and module quick-start files for version-specific changes; the guide includes installation, downloads, and a demo-based workflow for each module.

| Situation | What to check |
| --- | --- |
| A module does not open | Repair or reinstall the complete package and keep its runtime folders beside the executables. |
| The RAW and report do not match | Select the report for the same acquisition and inspect its run names and required columns. |
| reID cannot locate DIA-NN | Select the actual `diann.exe` file from a complete DIA-NN 2.0 or newer installation. |
| A saved result opens without figures | Keep its companion output folders together and check relocated artifact paths. |
| A search stops with a path-length error | Use a shorter local output path and start a fresh run in a new directory. |
| Results Q&A is unavailable | Use **Test connection** in Model settings. Choose **Custom API** to switch services. |

For help, open an [issue](https://github.com/BUAA-LiuLab/AIP-Scope/issues) with the module and version, Windows version, input/report format, relevant log message, and steps to reproduce the problem.

## Third-party components

The application packages contain third-party runtime components. Their license notices are retained with the distribution. DIA-NN is obtained separately and is governed by its own terms. This README does not assign an open-source license to the AIP applications.

## reID output revision

GUI 0.2.4 / Core 0.2.5.

DIA-NN 2.0 or newer is accepted by version and actual execution checks. Native prediction/conversion and schema checks passed for 2.0.2, 2.1.0, 2.2.0, 2.3.2, 2.5.0. This does not assert identical scientific results across DIA-NN versions. Use the selected DIA-NN to produce and convert its own library. Unknown options, invalid output schemas and incomplete execution are errors.

Completed reID searches retain the complete predicted library in two formats
under `results/prediction`, the full-library first-pass DIA-NN output and the
final DIA-NN output. Generated HALF first-pass output folders are not delivered.
`Provenance`, `run_provenance.json`, protocol and completed intermediate folders
are not retained in successful analysis output. Failed or cancelled searches
retain partial artifacts for inspection. `result.json` remains the GUI entry.
Scientific counts, recorded validation fields and frozen models are unchanged.
Paths embedded in original scientific records are historical, not active links.

The recorded paper232 run1936 demonstration originally used FULL and two HALF
first-pass searches. Its minimal delivery supplies source_0 FULL and the final
output; omitting HALF files does not change how that historical result was
produced or claim reproduction by the ordinary desktop full-first-pass route.
No RAW search was repeated for this packaging revision. Small synthetic FASTA
prediction/conversion checks are separate from the historical demonstration.
