# Subsurface Data Report

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ritachiarataccone/subsurface-data-report/blob/main/subsurface_data_report.ipynb)
<!-- TODO: Uncomment and update with your Zenodo Concept DOI after the first release
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
-->

Interactive Jupyter/Colab notebook tool for compiling subsurface data reports with WFS map integration, structured tables, JSON state persistence, and automated DOCX export.

This tool is provided as supplementary material to the article *"Underground truthing of seismogenic faults: best practices on using and reporting subsurface geophysical data"* by Giuseppe Vico, Rita Chiara Taccone, Francesco Emanuele Maesano, Mara Monica Tiberti, and Roberto Basili (Istituto Nazionale di Geofisica e Vulcanologia, Via di Vigna Murata, 605, 00143, Roma, Italy), submitted to *Annals of Geophysics*.

![Subsurface Data Report notebook interface](notebook_interface.jpg)

## Main Features

- **Unified Notebook Interface**: All interactive log tables, data uploads, and logos are accessible in a single, clean interface.
- **Open Source Python Logic**: The use of `ipywidgets`, `ipyleaflet` for the map, and `python-docx` allows for operation independent of legacy browser security constraints.
- **Integrated Interactive Map**: The tool interfaces with WFS services, loading the formats directly and presenting them on the map; it enables automatic zoom and visual inspection.
- **State Saving Support**: The state can be loaded or downloaded, and local persistence (where applicable) is maintained using JSON files.

## Usage Methods

Choose one of the following methods to run it:

### 1. Usage via Google Colab (No Installation Required)
The fastest way to use the tool without any local configuration is through Google Colab:
1. Click the **Open in Colab** badge above (or download `subsurface_data_report.ipynb` and upload it via **File** > **Upload notebook** on [Google Colab](https://colab.research.google.com/)).
2. Once the notebook opens in Colab, go to the menu and select **Run all**. The notebook will automatically install the necessary dependencies and display the interface.

### 2. Execution in your own Local Jupyter Environment
If you already have Python installed and prefer to manage the dependencies yourself:
1. Install the provided libraries:
   ```bash
   pip install -r requirements.txt
   ```
2. Start Jupyter Notebook or Jupyter Lab in this directory:
   ```bash
   jupyter lab
   ```
3. Open `subsurface_data_report.ipynb` via the Jupyter interface.

## Demo Datasets

The `Demo/` directory includes four example case studies (`ITCS103`, `ITCS128`, `ITCS131`, and `ITCS224`), each with its corresponding saved state JSON file (`Demo/<CASE>.json`) and supporting assets (WKT geometries, well/crustal model tables, and geological/seismic figures) that can be loaded directly into the tool to explore its workflow.

## Citation

If you use this software in your work, please cite it using the metadata in [`CITATION.cff`](CITATION.cff) (or via the **"Cite this repository"** button on GitHub).

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Acknowledgements

This work was supported by funding from the Joint Research Unit EPOS-Italia.

Part of this project was developed with the assistance of Antigravity IDE.
