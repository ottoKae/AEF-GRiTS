<p align="center">
  <img src="assets/logo.svg" width="176" alt="AEF-GRiTS">
</p>
<p align="center">
  <strong>A local data cube for AlphaEarth Foundations</strong><br>
  <em>One 10 m pixel, 64 features per year.</em>
</p>
<p align="center"><strong>English</strong> · <a href="README.zh-CN.md" lang="zh-CN">简体中文</a></p>
<p align="center">
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&amp;logoColor=white" width="98" alt="Python 3.10+"></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/version-0.2.1-orange" width="87" alt="Package 0.2.1"></a>
  <a href="docs/README.md"><img src="https://img.shields.io/badge/status-preview-237C73" width="88" alt="Preview"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GRiTS%20NC%201.0-226476" alt="GRiTS Noncommercial Software License 1.0"></a>
</p>
<p align="center">
  <a href="#earth-engine-projects-and-quotas"><img src="https://img.shields.io/badge/Earth_Engine-355977" width="84" alt="Earth Engine project"></a>
  <a href="#usage-examples"><img src="https://img.shields.io/badge/Parquet-117971" width="56" alt="Parquet reader"></a>
  <a href="#data-cube-structure"><img src="https://img.shields.io/badge/Zarr-v3-117971" width="61" alt="Zarr v3 arrays"></a>
  <a href="#data-cube-structure"><img src="https://img.shields.io/badge/GeoTIFF-375979" width="59" alt="GeoTIFF options"></a>
</p>
<p align="center">
  <a href="#visualizing-alphaearth">Maps</a> · <a href="#data-products">Product</a> · <a href="#data-cube-structure">Cube</a> · <a href="#data-quality-and-time-series">Quality</a><br>
  <a href="#quick-start">Start</a> · <a href="#usage-examples">Scripts</a> · <a href="#ai-agent">AI Agent</a> · <a href="#documentation-and-citation">Docs</a>
</p>

---

🛰️ [AEF-GRiTS](https://github.com/ottoKae/AEF-GRiTS) uses an authorized Earth Engine project.<br>
🌍 Keep native 10 m UTM pixels and annual provenance.<br>
📦 Store Parquet points or Zarr and GeoTIFF grids.<br>
📈 Compare places or [track one pixel across years](#data-quality-and-time-series).<br>
🤖 Plan work locally or via SSH with an [AI Agent](#ai-agent).

## Visualizing AlphaEarth

Which locations along the Yangtze near Wuhan most resemble the circled pixel in **2025**?

<a href="assets/yangtze-embeddings.png">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/yangtze-embeddings-mobile.png">
    <img src="assets/yangtze-embeddings.png" width="100%" alt="The Yangtze near Wuhan in 2025. The blue and violet composite traces the river bend. Gold areas have embeddings most similar to the circled pixel.">
  </picture>
</a>

**Legend**　The [RGB composite](https://developers.google.com/earth-engine/tutorials/community/satellite-embedding-01-introduction) reveals field patterns and the river channel using three embedding dimensions. The [similarity map](https://developers.google.com/earth-engine/tutorials/community/satellite-embedding-05-similarity-search) uses all 64. Colors run from dark purple to gold as similarity to the reference increases.

<details>
<summary>How we mapped the Wuhan window</summary>

- **Extent** · The archived 2025 grid `grid_114.05_30.25` uses UTM 50N (`EPSG:32650`), grid north up. The slice `[72:1064, 0:992]` spans 9.92 km on each side. All 984,064 pixels have complete, nonzero 64-dimensional vectors at 10 m.
- **Color** · Map `A01`, `A16` and `A09` to red, green and blue. Stretch each component linearly from −0.3 to +0.3 and clip at both ends. These colors represent learned features.
- **Similarity** · The reference is at zero-based row 177, column 525 of the full array. Cosine similarity is the dot product of two original vectors divided by the product of their lengths. Values ≤ 0.4 share the darkest color and 1 is brightest. This comparison is within one year. A bright area alone cannot establish land cover.

</details>

## Data products

[Google Satellite Embedding V1](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_SATELLITE_EMBEDDING_V1_ANNUAL) encodes a year of observations from multiple sources into one vector per pixel. The Earth Engine collection is `GOOGLE/SATELLITE_EMBEDDING/V1/ANNUAL`.

| Field | Interpretation |
| --- | --- |
| Annual vector | The point tool accepts 2017–2025. Each label covers one calendar year. Verify catalog availability and pixel coverage. |
| `A00`–`A63` | 64 learned, unitless components between −1 and +1. No single dimension corresponds to a spectral band or land cover class. |
| Native pixel | 10 m × 10 m, located by the source asset’s UTM projection and affine transform. |
| Quality | The 64 features carry no separate cloud or QA band. Check finite values, completeness flags and annual provenance. |

## Data cube structure

**Target grid reference**　Points use the source asset’s native 10 m UTM grid. Dense grids start with a target raster. The `native-utm-v1` protocol checks source pixel boundaries against it. Tile IDs organize the archive. Verify the actual grids before joining different products.

<a href="assets/native-cube.svg">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/native-cube-mobile.svg">
    <img src="assets/native-cube.svg" width="100%" alt="A reference grid in 17NQA, annual Zarr stores for 2017 and 2025, and a map of 256 valid pairs. Row 8, column 8 scores 0.949.">
  </picture>
</a>

**Reading the diagram** This separate example uses a 160 m × 160 m window inside `17NQA` (UTM 17N). The reference raster is on the left and two independent single-year Zarr stores are in the middle. The map shows cosine similarity calculated from the archive, from pale yellow (0.87) to deep blue (0.96). All 256 pixels have valid pairs. The orange outline marks zero-based row 8, column 8, with a score of **0.949**.

| Selection | Grid and output |
| --- | --- |
| Points | WGS84 coordinates locate the pixel. Prefer a complete vector in the local UTM zone. A valid overlapping source keeps its own native grid and provenance. Each sample occupies one Parquet row. |
| MGRS | Select the 10 m target grid by ID from the [bundled buffered tile index](aef_grits/data/README.md). |
| Tessera 0.1° | Geographic cells define the area. The pixels keep their 10 m UTM grid and the vectors still come from AEF. |
| Reference raster | The file supplies the CRS, transform and shape. Sources must share the CRS, 10 m spacing and pixel boundaries. |

Dense grids reject cross-zone filling and shifted pixels. Reversing the row order is lossless. Uncovered pixels stay `NaN`. Each grid has a Zarr v3 `embeddings` array of `float32` values in `[time, band, y, x]` order. Each store pictured above has shape `1 × 64 × 16 × 16`.

<details>
<summary>Compression, GeoTIFF delivery and resuming a run</summary>

- Zarr uses `(1,64,64,64)` chunks, `(1,64,512,512)` shards and Blosc Zstd level 7 without shuffle. Compression preserves the stored float32 values. Readers decompress automatically.
- Choose either `--export-geotiff` to retain Zarr and annual TIFFs, or `--geotiff-only` to keep TIFFs, catalog and reports. Each DEFLATE TIFF has 64 float32 bands, CRS, transform, band names and NaN NoData. The exporter explicitly enables BigTIFF at 4 GiB uncompressed or above.
- TIFF-only runs still need space for both a task-owned Zarr cache and the TIFFs. The cache is removed only after successful validation and kept for recovery on failure. Recovery checks the frozen manifest offline. It cannot detect later cloud revisions. Read TIFFs with QGIS or Rasterio. Their catalog is incompatible with `AEFZarr` and `AEFResolver`.
- On Linux NTFS/NTFS3, deliver only completed Parquet or Zarr products. Keep active state and staging on ext4/XFS. TIFF export is disabled there. See [storage guidance](docs/guides/ntfs-safe-download.md).
- Use one writer per output directory. Match input content and order, years, grid, format, source versions and checkpoints before resuming. Start a new directory for legacy outputs or additional years. See [native grid migration](docs/releases/native-utm-release-20261102.md).

</details>

## Data quality and time series

**What happens when we hold the location fixed?** The Wuhan maps compare places in one year. Here each of [four example points in the Pearl River Delta](webapp/static/example-points.csv) is compared with itself in **2017 and 2025**.

| Example point | Cosine similarity between years |
| --- | ---: |
| `demo_1` | 0.876 |
| `demo_2` | 0.956 |
| `demo_3` | **0.819** |
| `demo_4` | 0.970 |

All four pairs are valid. `demo_3` has the lowest similarity. The sample omits 2018–2024. The two endpoints cannot date a change or establish an annual trend. [Reproduce these scores](#compare-years-in-parquet)

1. **Locate the pixel.** Compare annual `source_asset`, `source_crs`, row, column and pixel center. Each point shard has a `.native.json` file recording source versions and grids. Assets can differ by year. The pixel footprint must match.
2. **Check both vectors.** Require `aefYYYY_complete`, 64 finite components and a nonzero norm. A completed grid can contain all-NaN pixels. Report valid counts and keep gaps instead of filling them with zeros.
3. **Interpret the score.** Divide the dot product by the product of both norms. A cosine near 1 means similar directions. A score of 0.819 has no units and gives no percentage or area of change. For annual series, retain the actual years and break the line across missing years.

## Quick start

> **Testing preview**　Start with a small job and check the output before scaling up.

### Start offline

Run from a source checkout with Python 3.10 or later. We recommend 3.11 or 3.12. In PowerShell, remove each trailing `\` and join the Bash command onto one line.

```bash
python -m pip install ".[download,web]"
```

Alternatively, use the [Conda environment](environment-download.yml) with `conda env create -f environment-download.yml` and `conda activate aef_grits_download`. Reserve a writable folder at `../aef-demo` for the example.

```bash
aef-grits-points --samples webapp/static/example-points.csv \
  --years 2017 2025 --out-dir ../aef-demo/points \
  --workers 1 --validate-only
```

Open `../aef-demo/points/validation_report.json`. Expect `valid=true`, `rows=4` and `feature_count=128` (two years of 64 features per row). This step writes local validation files without any embedding values. If you have data, [read Parquet or Zarr](#usage-examples) directly.

CSV or Parquet inputs need unique `sample_id` values and WGS84 `lon` and `lat`. Shapefile, GeoPackage and GeoJSON inputs need a declared CRS. Check `--geometry-mode` before sampling polygons.

<details>
<summary>Optional grid estimate and AOI lookup</summary>

```bash
aef-grits-grid --grid-scheme mgrs --tiles 17NQA \
  --years 2017 2025 --out-dir ../aef-demo/plan \
  --workers 1 --plan-only
```

Two years of the entire `17NQA` tile amount to **57.49 GiB** of uncompressed features. Allow additional space for caches and exports. The offline `--plan-only` check cannot verify remote grid alignment. The downloader checks it before writing.

To recreate the diagram, use a 16 × 16 reference raster in `EPSG:32617`. Set its upper-left outer corner to (737000, 88580) m and its pixel steps to (+10, −10) m. Replace `--grid-scheme mgrs --tiles 17NQA` with `--grid-scheme reference --reference window.tif --tile-id 17NQA` and choose a separate planning directory. The two-year window holds **128 KiB** of uncompressed features.

For your own AOI, replace `province.shp` below. A boundary or bounding box identifies intersecting grids. Check each grid’s extent before downloading. See the [Anhui example](docs/examples/anhui-grid-lookup-example.md).

```bash
python -m scripts.resolve_aef_grid_ids --aoi province.shp \
  --schemes mgrs tessera_0p1 --out-dir ../aef-demo/grid-lookup
```

</details>

### Earth Engine projects and quotas

Online verification and downloads use your project’s quota. Google credentials identify the user. The **Cloud Project ID** assigns requests and compute usage to a project. Copy the ID from the project selector in Google Cloud. The display name and email address are different identifiers. [Register the project for Earth Engine, enable the API and grant your account access](https://developers.google.com/earth-engine/guides/access).

<details>
<summary>Where to set the Project ID and how to budget EECU usage</summary>

| Interface | Project ID setting |
| --- | --- |
| CLI | Set `--project` for one job. |
| Shell | Use a session variable for a default project. |

- Pass `--project YOUR_GEE_PROJECT` on the command line.
- In PowerShell, use `$env:AEF_GRITS_PROJECT = 'YOUR_GEE_PROJECT'`.
- On Linux or macOS, use `export AEF_GRITS_PROJECT=YOUR_GEE_PROJECT`.

The CLI checks `--project` → `AEF_GRITS_PROJECT` → the selected credentials’ default project. Configure SSH jobs on the remote host. Keep actual IDs and credentials in private runtime settings.

**Budget compute before increasing concurrency.** EECU-hours measure server computation. Download volume and elapsed time are separate metrics. These noncommercial tiers were checked on 2026-12-08. See the [current rules](https://developers.google.com/earth-engine/guides/noncommercial_tiers).

| Tier | Monthly EECU-hours and eligibility |
| --- | --- |
| Community | 150 with a verified noncommercial project |
| Contributor | 1,000 with an active billing account |
| Partner | Up to 100,000 by application and approval |

Verified noncommercial Earth Engine use remains free under Contributor. Other Cloud services may charge. Quotas renew at midnight Pacific Time on the first of each month. Choose a tier in [Earth Engine configuration](https://console.cloud.google.com/earth-engine/configuration) and track usage in Cloud Monitoring.

- Test a small job and reuse checkpoints. Tune `--workers` and the shared `--global-request-limit` within memory and [request quotas](https://developers.google.com/earth-engine/guides/usage). Adding CPUs or workers cannot raise Google’s quotas.
- Keep a workload on one project. After monthly exhaustion, use restricted mode, wait for renewal or apply for a higher tier. The tool does not rotate projects to bypass quotas. See the [multi-project rules](https://developers.google.com/earth-engine/guides/noncommercial_tiers#multiple_projects_and_quota_farming).
- To migrate, verify new access, stop the old writer and restart with the new `--project` and matching data settings, output and checkpoints. Environment changes affect new processes only. Restarts leave usage counters intact.

</details>

**Log in if needed.** Skip login if credentials are configured. Download commands never launch a browser for authentication. For a first local login, replace `YOUR_GEE_PROJECT` with your project ID.

```bash
aef-grits-auth login --source earthengine --auth-mode localhost --project YOUR_GEE_PROJECT
```

**Verify access and the output path.** The `auto` order is explicit Application Default Credentials (ADC), current user’s Earth Engine credentials, then local or cloud ADC. Invalid explicit credentials stop the check. See [authentication](docs/guides/authentication.md).

```bash
aef-grits-auth verify --source auto --project YOUR_GEE_PROJECT --check-aef
aef-grits-doctor --auth-source auto --project YOUR_GEE_PROJECT --output ../aef-demo
```

### Download only the four points

For a comparison across years, use [four points in the Pearl River Delta](webapp/static/example-points.csv). Each point falls in the same native pixel in 2017 and 2025 (UTM 49N).

Confirm the account, project, budget and folder before running this command. Data stream directly to local storage without a Google Drive staging step. The legacy Drive point exporter supports planning only.

```bash
aef-grits-points --samples webapp/static/example-points.csv \
  --years 2017 2025 --out-dir ../aef-demo/points \
  --workers 1 --project YOUR_GEE_PROJECT
```

In `../aef-demo/points`, check `report.json`, `catalog.parquet`, `shards/part*.parquet` and each matching `.native.json`. Compare the sample count with `complete_rows`, then check the pixels below. The source checkout includes the coordinates. Obtain the embedding values through your own authorized project.

<details>
<summary>Use the local browser interface</summary>

```bash
python webapp/app.py
```

Open `http://127.0.0.1:5555`, enter the Earth Engine project and choose points or a grid, years and output. Review the preflight report before confirming the download.

On a shared server, enable per-user OAuth and have each user select an authorized project. Avoid a global project fallback. See [web deployment](webapp/README.md).

</details>

<a name="read-results"></a>

## Usage examples

### Compare years in Parquet

Run from the source directory. List the years present in the local dataset, putting the baseline first. For each point the script checks native CRS and center, then prints the ID, baseline year, comparison year and cosine. Unmatched pairs return `nan`.

```python
import numpy as np
from aef_grits import open_aef_point_dataset

years = [2017, 2025]
ds = open_aef_point_dataset("../aef-demo/points", years=years)

def unit_vector(row, year):
    key = f"aef{year}_"
    if not row[key + "complete"]:
        return None
    x = np.array([row[f"{key}center_A{i:02d}"] for i in range(64)], dtype=float)
    length = np.linalg.norm(x)
    if np.isfinite(length) and length > 0:
        return x / length
    return None

for batch in ds.iter_batches(years=years):
    for _, row in batch.iterrows():
        ref = unit_vector(row, years[0])
        for y in years[1:]:
            v = unit_vector(row, y)
            score = np.nan
            if ref is not None and v is not None:
                keys = ("crs", "center_x", "center_y")
                if all(row[f"aef{years[0]}_source_{k}"] == row[f"aef{y}_source_{k}"]
                       for k in keys):
                    score = ref @ v
            print(row["sample_id"], years[0], y, f"{score:.3f}")
```

For the example coordinates, the lowest result is `demo_3 2017 2025 0.819` and the highest is `demo_4 2017 2025 0.970`. If the [archived scores](#data-quality-and-time-series) differ, compare source versions, pixel centers and shard manifests. The [native delivery checks](tooling/diagnostics/native_delivery_20261101/README.md) describe two shard layouts and the grid readback tests.

<details>
<summary>Recompute the map from two existing annual Zarr stores</summary>

This example is independent of the point download. Substitute two annual stores on the same grid. If a single Zarr store holds both years, point `a` and `b` at that store. The script reads the upper-left 16 × 16 window. The end indices in `read_window` are exclusive. For the reference window pictured above, `256 256 0.949` gives valid pairs, total pixels and the selected score. The pixel center is (737085, 88495) m.

```python
from pathlib import Path
import numpy as np
from aef_grits.store import AEFZarr

root = Path("../aef-demo/windows")
a, b = [AEFZarr(root / f"{y}.zarr") for y in (2017, 2025)]
assert a.crs == b.crs and a.transform == b.transform
assert a.bands == b.bands == [f"A{i:02d}" for i in range(64)]
x, y = [c.read_window(0, 16, 0, 16, years=[yr])[0].astype(float)
        for c, yr in [(a, 2017), (b, 2025)]]
assert x.shape == y.shape == (64, 16, 16)
den = np.linalg.norm(x, axis=0) * np.linalg.norm(y, axis=0)
valid = np.isfinite(den) & (den > 0)
cosine = np.full(den.shape, np.nan)
np.divide((x * y).sum(axis=0), den, out=cosine, where=valid)
print(valid.sum(), valid.size, f"{cosine[8, 8]:.3f}")
```

Use `sample_at` for a coordinate and `sample_patches` for neighborhoods. Specify the coordinate CRS and keep the same window and band order each year. See [data layout](docs/reference/data-layout.md).

</details>

<a name="agent-assisted-downloads"></a>
<a name="agent-assisted-local-and-ssh-downloads"></a>

## AI Agent

Ask a skill-aware agent to read [aef-grits-download](.agents/skills/aef-grits-download/SKILL.md) from a source checkout. The Python wheel omits the skill. The agent uses the same CLI commands.

> Use $aef-grits-download. First inspect local files in read-only mode for complete results at the four example points in 2017 and 2025. If missing, run only an offline preflight in the designated new folder. Report point count, years, dimensions, expected shards and missing prerequisites. Do not log in, download, overwrite or transfer data.

Read-only inspection leaves the archive intact. Offline preflight writes small state files. For execution, specify the host, inputs, years, budget and storage. SSH also needs the alias and remote Python environment. Results stay on that host by default. Login, deletion and transfers require separate approval. See the [command checks](.agents/skills/aef-grits-download/references/commands.md) and [SSH guide](.agents/skills/aef-grits-download/references/ssh.md).

## Documentation and citation

**[GRiTS Noncommercial Software License 1.0](LICENSE)**　Starting with `0.2.1`, project-owned code is free for noncommercial research, teaching and personal projects. **Commercial use and paid delivery are prohibited**, including paid client work by universities, internal business use and paid APIs. Earlier versions and third-party materials retain their original terms.

- **Build and resume**　[Documentation index](docs/README.md) · [Direct streaming](docs/reference/direct-streaming.md) · [Memory, workers and retries](docs/guides/resource-bounded-download.md) · [Linux and macOS](docs/guides/linux-macos-download.md)
- **Verify the data**　[Native alignment](docs/validation/native-alignment-implementation-20261101.zh-CN.md) · [Coverage checks](docs/guides/aef-coverage-check.zh-CN.md) (both in Chinese) · [Source map](docs/reference/source-map.md)
- **Development**　[Cross-platform verification](docs/validation/cross-platform-certification.md) · [CI configuration](.github/workflows/cross-platform.yml) · [Contributing](CONTRIBUTING.md) · [Issues](https://github.com/ottoKae/AEF-GRiTS/issues). CI targets Python 3.11 and 3.12 on Windows, Linux and macOS. Remove private paths, project IDs and credentials before reporting an issue.
- **Software**　[AEF-GRiTS](https://github.com/ottoKae/AEF-GRiTS) belongs to [GRiTS Data Cubes](https://github.com/ottoKae/GRiTS_Data_Cubes_Agent). Cite the version or commit you used.
- **Model paper**　[Brown, Kazmierski, Pasquarella et al. (2025), AlphaEarth Foundations](https://arxiv.org/abs/2507.22291).
- **Data and figures**　Both figures use archived [Google Satellite Embedding V1](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_SATELLITE_EMBEDDING_V1_ANNUAL) values. The grid and cube drawings are schematic. The [dataset terms and attribution](https://developers.google.com/earth-engine/guides/aef_on_gcs_readme) specify [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This license applies to the data separately from the software.

The AlphaEarth Foundations Satellite Embedding dataset is produced by Google and Google DeepMind.
