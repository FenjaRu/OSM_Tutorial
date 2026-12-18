# Introduction to OSMnx: Mapping Municipalities in Styria

## About this tutorial

This tutorial demonstrates how to download spatial data from OpenStreetMap directly into Python using OSMnx and how to process and visualise it using GeoPandas and Matplotlib.

The example uses municipality boundaries in and around Styria, Austria. The aim is to learn a simple workflow that can be adapted to other study areas and types of geographical data.

The Jupyter Notebook accompanies a short video tutorial created from Fenja Runfors for the Spatial Data Science (GIS2) course at University-Graz.

## Data

The spatial data comes from [OpenStreetMap](https://www.openstreetmap.org/) and is retrieved using OSMnx. No manual data download is required before running the notebook.

- **Study area:** Styria, Austria
- **OSM tag:** `admin_level=8`
- **Geometry types:** Polygon and MultiPolygon
- **Original CRS:** WGS 84 (EPSG:4326)
- **CRS for visualisation:** WGS 84 / UTM zone 33N (EPSG:32633)

An internet connection is required when the data is first downloaded. The resulting GeoJSON file is saved locally and reused on subsequent runs.

**Note:** The dataset is not an official or complete set of Styrian municipality boundaries. Graz, for example, is a statutory city represented at a different administrative level in OSM and is not included in the level-8 query. Features may also extend beyond the study area, and OSM data can change over time.

## Installation

### 1. Download the repository

Clone this repository using its GitHub URL or select **Code → Download ZIP** on GitHub and extract the ZIP file.

Open the repository folder in VS Code or navigate to it in your terminal.

### 2. Create a Python environment

Python 3.12 or later is required by the project's `pyproject.toml`. Python 3.12 is recommended.

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install the dependencies

Run the following command from the repository folder containing `pyproject.toml`:

```bash
python -m pip install .
```

This installs the libraries needed for the tutorial, including OSMnx, GeoPandas, Pandas, Matplotlib and the Jupyter Notebook dependencies. Conda is not required.

## Running the notebook

1. Open `OSMnx_Tutorial.ipynb` in VS Code with the Python and Jupyter extensions installed.
2. Select the Python interpreter from the newly created `.venv` as the notebook kernel.
3. Run all cells in order from top to bottom.

Alternatively, launch Jupyter Notebook from the activated environment:

```bash
jupyter notebook
```

Open `OSMnx_Tutorial.ipynb` in the browser.

The first run may take a few minutes, depending on the OpenStreetMap API and internet connection. If the download fails, retry later.

## Tutorial workflow

1. Import the Python libraries and define relative file paths.
2. Specify the study area and OSM tags, then download the spatial features using OSMnx or load the existing local file.
3. Filter the features to retain administrative municipality polygons and relevant attributes.
4. Reproject and visualise the municipality boundaries.
5. Export the results as a GeoJSON file.

The notebook automatically creates the `Data/` folder. The output file is `Data/municipalities_styria.geojson`, which can also be opened in QGIS.

## Try it yourself

Change the `place` and `tags` variables to explore another geographical area or type of feature. For example, try downloading parks with `{"leisure": "park"}` or buildings with `{"building": True}`.

Remember to use a new output filename when changing the query, so the notebook does not load the old dataset. Adapt or remove the municipality-specific filtering when downloading other feature types.

## References

- [OSMnx documentation](https://osmnx.readthedocs.io/)
- [GeoPandas documentation](https://geopandas.org/)
- [OpenStreetMap tags and administrative boundaries](https://wiki.openstreetmap.org/wiki/Tag:boundary%3Dadministrative)

**Data attribution:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). OpenStreetMap data is available under the Open Database License (ODbL).
