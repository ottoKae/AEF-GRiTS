<p align="center">
  <img src="assets/logo.svg" width="176" alt="AEF-GRiTS">
</p>
<p align="center">
  <strong>AlphaEarth Foundations 年度嵌入立方体</strong><br>
  <em>逐年读取同一 10 m 像元的 64 维特征。</em>
</p>
<p align="center"><a href="README.md" lang="en">English</a> · <strong>简体中文</strong></p>
<p align="center">
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&amp;logoColor=white" width="98" alt="Python 3.10+"></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/version-0.2.1-orange" width="87" alt="软件包 0.2.1"></a>
  <a href="docs/README.md"><img src="https://img.shields.io/badge/status-preview-237C73" width="88" alt="预览版"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GRiTS%20NC%201.0-226476" alt="GRiTS 非商业软件许可 1.0"></a>
</p>
<p align="center">
  <a href="#earth-engine-项目与额度"><img src="https://img.shields.io/badge/Earth_Engine-355977" width="84" alt="Earth Engine 项目"></a>
  <a href="#脚本示例"><img src="https://img.shields.io/badge/Parquet-117971" width="56" alt="Parquet 读取"></a>
  <a href="#数据立方体结构"><img src="https://img.shields.io/badge/Zarr-v3-117971" width="61" alt="Zarr v3 数组"></a>
  <a href="#数据立方体结构"><img src="https://img.shields.io/badge/GeoTIFF-375979" width="59" alt="GeoTIFF 选项"></a>
</p>
<p align="center">
  <a href="#alphaearth-可视化">地图示例</a> · <a href="#数据产品">产品</a> · <a href="#数据立方体结构">立方体</a> · <a href="#质量与时间序列">时序质量</a><br>
  <a href="#快速开始">上手</a> · <a href="#脚本示例">脚本</a> · <a href="#ai-agent">AI Agent</a> · <a href="#文档与引用">文档</a>
</p>

---

🛰️ [AEF-GRiTS](https://github.com/ottoKae/AEF-GRiTS) 从已授权的 Earth Engine 项目获取年度卫星嵌入。<br>
🌍 保留 10 m UTM 网格和逐年来源。<br>
📦 点存 Parquet，格网存 Zarr 或 GeoTIFF。<br>
📈 同年比较位置，或[固定像元比较年份](#质量与时间序列)。<br>
🤖 让 [AI Agent](#ai-agent) 在本机或通过 SSH 规划任务。

## AlphaEarth 可视化

在 **2025 年** 的长江武汉段，哪些地方与圈中的像元最相似？

<a href="assets/yangtze-embeddings.zh-CN.png">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/yangtze-embeddings-mobile.zh-CN.png">
    <img src="assets/yangtze-embeddings.zh-CN.png" width="100%" alt="2025 年长江武汉段。蓝紫色伪彩色图展示河湾与地块纹理，金橙色区域的 64 维嵌入与圆圈中的参考像元更相似。">
  </picture>
</a>

**图例**　[伪彩色图](https://developers.google.com/earth-engine/tutorials/community/satellite-embedding-01-introduction)用三个嵌入维度呈现河道和地块纹理。[相似度图](https://developers.google.com/earth-engine/tutorials/community/satellite-embedding-05-similarity-search)使用全部 64 维，颜色由暗紫到金黄，越亮的像元与参考向量越相似。

<details>
<summary>查看武汉示例的制图参数</summary>

- **范围**　2025 年的归档样窗 `grid_114.05_30.25`，UTM 50N（`EPSG:32650`），格网北向上。取 `[72:1064, 0:992]`，边长 9.92 km。984,064 个 10 m 像元的 64 维向量均完整且非零。
- **颜色**　将 `A01`、`A16`、`A09` 分别映射到红、绿、蓝，按 −0.3 至 +0.3 统一线性拉伸，两端截断。颜色用于显示嵌入特征。
- **相似度**　参考像元在原数组的第 177 行、第 525 列（从 0 开始）。余弦相似度为两个原始向量的点积除以各自模长的乘积，≤ 0.4 显示为最暗色，1 为最亮色。这是同年空间对照，亮区本身不能确定地类。

</details>

## 数据产品

[Google Satellite Embedding V1](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_SATELLITE_EMBEDDING_V1_ANNUAL) 将一年内多源地球观测编码为每像元一个向量。Earth Engine 集合为 `GOOGLE/SATELLITE_EMBEDDING/V1/ANNUAL`。

| 要素 | 含义与读法 |
| --- | --- |
| 年份 | 点位工具接受 2017–2025 年。标签对应自然年。实际可用性取决于数据目录和像元覆盖。 |
| `A00`–`A63` | 64 个学习得到的特征分量，无量纲，取值在 −1 至 +1 之间。各维没有独立的光谱或地类含义。 |
| 像元 | 10 m × 10 m，按源资产的 UTM 投影和仿射变换定位。 |
| 质量 | 这 64 维中没有云量或 QA 波段。另查有效值、完整性标记和逐年来源。 |

## 数据立方体结构

**初始目标格网参考**　点位以源资产的原生 10 m UTM 网格为准。连续格网先确定目标栅格，再按 `native-utm-v1` 核对源像元边界。瓦片编号用于选区和归档，跨产品比较仍要核对实际网格。

<a href="assets/native-cube.zh-CN.svg">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/native-cube-mobile.zh-CN.svg">
    <img src="assets/native-cube.zh-CN.svg" width="100%" alt="17NQA 参考窗口、2017 和 2025 年两份 Zarr 与相似度图。256 个像元可配对，行 8 列 8 为 0.949。">
  </picture>
</a>

**读图**　这里换用 `17NQA` 内的 160 m × 160 m 参考窗口（UTM 17N）。左侧为参考栅格，中间为两份独立的单年 Zarr。右图由归档值逐像元计算，浅黄到深蓝表示相似度从 0.87 到 0.96。256 个像元都能配对。橙框标出行、列索引均为 8 的像元（从 0 计数），相似度为 **0.949**。

| 选区入口 | 格网与输出 |
| --- | --- |
| 点位 | 用 WGS84 经纬度定位，优先取本地 UTM 分带的完整向量。重叠区若改用其他有效源，保留它的原生网格及来源。每个样本占 Parquet 一行。 |
| MGRS | 随包提供[带缓冲区的瓦片索引](aef_grits/data/README.md)。按 ID 选择 10 m 目标格网。 |
| Tessera 0.1° | 经纬度格子定义选区，像元仍是 UTM 10 m，内容始终是 AEF 嵌入。 |
| 参考栅格 | 由参考文件指定 CRS、仿射变换和行列数。只接受同投影、10 m、像元边界重合的源。 |

连续格网不跨 UTM 分带补值，不对错位像元重采样。南北行序可无损翻转，空位保留 `NaN`。每个格网的 Zarr v3 数组 `embeddings` 按 `[time, band, y, x]` 排列，存为 `float32`。图中每份为 `1 × 64 × 16 × 16`。

<details>
<summary>压缩、GeoTIFF 交付与续传条件</summary>

- Zarr 块为 `(1,64,64,64)`，分片为 `(1,64,512,512)`。Blosc Zstd 7 级、无 shuffle，对存入的 float32 无损。读取时自动解压。
- `--export-geotiff` 保留 Zarr 和年度 TIFF。`--geotiff-only` 仅交付 TIFF、目录和报告，两者互斥。每年 64 个 float32 波段，保留 CRS、变换、波段名与 NaN 空值，使用 DEFLATE。未压缩达到 4 GiB 时显式启用 BigTIFF。
- 仅交付 TIFF 时仍需为任务专用临时 Zarr 和 TIFF 同时预留空间。校验通过后才清理该缓存，失败时保留供续传。已有成品恢复依赖冻结清单，无法证明云端未变。用 QGIS 或 Rasterio 读 TIFF，不能把其目录传给 `AEFZarr` 或 `AEFResolver`。
- 在 Linux 的 NTFS/NTFS3 目标盘上，只交付完成的 Parquet 或 Zarr。活动状态及暂存放在 ext4/XFS，禁用 TIFF 导出。详见[安全写盘](docs/guides/ntfs-safe-download.zh-CN.md)。
- 每个目录只允许一个写入进程。续传时核对输入内容与顺序、年份、格网、输出格式、源版本及检查点。旧协议或新增年份另建目录，保留原成果。参见[原生格网迁移](docs/releases/native-utm-release-20261102.md)。

</details>

## 质量与时间序列

**换一个问题，把位置固定下来。** 武汉图比较同一年里的不同地点。这里取[珠三角四个示例点](webapp/static/example-points.csv)，每个点只比较自己的 **2017 年和 2025 年** 两个向量。

| 示例点 | 两期余弦相似度 |
| --- | ---: |
| `demo_1` | 0.876 |
| `demo_2` | 0.956 |
| `demo_3` | **0.819** |
| `demo_4` | 0.970 |

四个样点均可配对，`demo_3` 的两期向量最不相似。样本没有 2018–2024 年的数据，无法判断何时发生变化，也不能将这两个年份连成逐年趋势。[用脚本复核](#从-parquet-比较两年)

1. **先认准位置。** 查看每年的 `source_asset`、`source_crs`、行列号和像元中心。点位分片旁的 `.native.json` 保存源版本与格网。资产可随年份更换，比较时须确认像元足迹一致。
2. **再判定有效性。** 检查 `aefYYYY_complete`、64 维是否均有限以及向量长度是否大于零。格网写入完成仍可能有全 NaN 的像元。保留缺口并报告有效数，避免用零填充。
3. **最后比较。** 余弦相似度是两向量点积除以各自长度之积。越接近 1，方向越相近。0.819 是无量纲相似度，不能换算成变化面积或百分比。逐年序列应列出实际年份，遇到缺年就断开。

## 快速开始

> **测试预览**　请先用小样本核对结果，再扩大下载范围。

### 先做离线预检

从源码目录运行。Python 需 3.10 或更高，建议使用 3.11 或 3.12。命令中的 `\` 用于 Bash 换行，在 PowerShell 中请去掉行末的 `\` 并合成一行。

```bash
python -m pip install ".[download,web]"
```

也可按 [Conda 环境文件](environment-download.yml) 执行 `conda env create -f environment-download.yml` 和 `conda activate aef_grits_download`。在可写磁盘上为示例预留独立目录 `../aef-demo`。

```bash
aef-grits-points --samples webapp/static/example-points.csv \
  --years 2017 2025 --out-dir ../aef-demo/points \
  --workers 1 --validate-only
```

打开 `../aef-demo/points/validation_report.json`。示例应有 `valid=true`、`rows=4`、`feature_count=128`（每行两年各 64 维）。此步只写本地预检文件，不含嵌入值。已有成果可直接[读取 Parquet 或 Zarr](#脚本示例)。

CSV 或 Parquet 需包含唯一的 `sample_id` 及 WGS84 的 `lon`、`lat`。Shapefile、GeoPackage、GeoJSON 需声明坐标系。面要素先确认 `--geometry-mode` 的取样方式。

<details>
<summary>可选的格网预估与 AOI 查号</summary>

```bash
aef-grits-grid --grid-scheme mgrs --tiles 17NQA \
  --years 2017 2025 --out-dir ../aef-demo/plan \
  --workers 1 --plan-only
```

两期整瓦片 `17NQA` 的原始特征量约为 **57.49 GiB**，须另计缓存和导出空间。`--plan-only` 不联网，不能核验实际源格网，执行前会再次检查。

复算结构图只需一个对齐的参考栅格。将 `window.tif` 设为 `EPSG:32617`，左上角外边界为 (737000, 88580) m，16 行 × 16 列，像元步长为 (+10, −10) m。把上面命令中的 `--grid-scheme mgrs --tiles 17NQA` 替换为 `--grid-scheme reference --reference window.tif --tile-id 17NQA`，改用独立的规划目录。两期窗口的未压缩特征仅 **128 KiB**。

已有范围文件时，把下面的 `province.shp` 换成自己的 AOI。按边界或包围盒查到的是相交格网的编号，需再确认每个格网的下载范围。参见[安徽示例](docs/examples/anhui-grid-lookup-example.md)。

```bash
python -m scripts.resolve_aef_grid_ids --aoi province.shp \
  --schemes mgrs tessera_0p1 --out-dir ../aef-demo/grid-lookup
```

</details>

### Earth Engine 项目与额度

联网验证和下载会使用所选项目的额度。Google 凭据确定使用者身份，**Cloud Project ID** 决定用量归属。从 Google Cloud 项目选择器复制 ID，区别于显示名称和邮箱。项目需[注册 Earth Engine、启用 API 并授予账号访问权限](https://developers.google.com/earth-engine/guides/access)。

<details>
<summary>在哪里填写 Project ID，如何核算 EECU 用量</summary>

| 入口 | Project ID 设置 |
| --- | --- |
| 命令行 | 用 `--project` 指定本次任务的项目。 |
| 终端 | 通过会话环境变量设置默认项目。 |

- CLI 选项为 `--project YOUR_GEE_PROJECT`。
- PowerShell 会话使用 `$env:AEF_GRITS_PROJECT = 'YOUR_GEE_PROJECT'`。
- Linux/macOS 终端使用 `export AEF_GRITS_PROJECT=YOUR_GEE_PROJECT`。

命令行优先级为 `--project` → `AEF_GRITS_PROJECT` → 所选凭据的默认项目。SSH 任务需在远端配置。真实 ID 与凭据仅放在执行主机的私有配置中。

**先规划计算额度，再调整并发。** EECU-hours 计量服务端计算消耗，与下载 GB 数和任务用时分开统计。以下为 2026-12-08 核对的非商业等级，使用前查阅[最新官方规则](https://developers.google.com/earth-engine/guides/noncommercial_tiers)。

| 等级 | 每月 EECU-hours 和要求 |
| --- | --- |
| Community | 150，已验证的非商业项目 |
| Contributor | 1,000，需关联有效账单账户 |
| Partner | 最高 100,000，申请并获批 |

Contributor 的已验证非商业 Earth Engine 使用仍免费，其他 Cloud 服务可能收费。每月 1 日太平洋时间零点恢复额度。在 [Earth Engine 配置页](https://console.cloud.google.com/earth-engine/configuration)选择等级，通过 Cloud Monitoring 查看用量。

- 先小批实测并复用检查点。按内存和[请求额度](https://developers.google.com/earth-engine/guides/usage)调整 `--workers` 与共享的 `--global-request-limit`。本地增加 CPU 或线程不会增加 Google 额度。
- 同一工作负载使用一个项目。额度用完时可使用受限模式、等待恢复或申请更高等级。工具不提供轮换项目绕过额度的功能，详见[多项目规则](https://developers.google.com/earth-engine/guides/noncommercial_tiers#multiple_projects_and_quota_farming)。
- 迁移时先验证新权限、停止旧写入进程，再以新 `--project` 和相同的数据设置、输出及检查点路径续传。环境变量只影响新进程。重启不会清零用量。

</details>

**按需登录。** 已配置凭据可跳过登录。下载命令不会主动弹出授权页。首次本机登录时将 `YOUR_GEE_PROJECT` 替换为你的项目 ID。

```bash
aef-grits-auth login --source earthengine --auth-mode localhost --project YOUR_GEE_PROJECT
```

**验证访问和输出目录。** `auto` 按顺序查找显式配置的应用默认凭据（ADC）、当前用户的 Earth Engine 凭据、本地或云端 ADC。显式凭据无效时会停止。详见[认证指南](docs/guides/authentication.zh-CN.md)。

```bash
aef-grits-auth verify --source auto --project YOUR_GEE_PROJECT --check-aef
aef-grits-doctor --auth-source auto --project YOUR_GEE_PROJECT --output ../aef-demo
```

### 只下载四个点

用[珠三角的四个示例点](webapp/static/example-points.csv)比较 2017 和 2025 年。每个点在两个年份都落在同一原生像元内（UTM 49N）。

确认账号、项目、预算和目录后执行下列命令。数据直接写入本机，无需经 Google Drive 中转。旧版 Drive 点位导出器仅支持规划。

```bash
aef-grits-points --samples webapp/static/example-points.csv \
  --years 2017 2025 --out-dir ../aef-demo/points \
  --workers 1 --project YOUR_GEE_PROJECT
```

在 `../aef-demo/points` 核对 `report.json`、`catalog.parquet`、`shards/part*.parquet` 和对应的 `.native.json`。先检查行数和 `complete_rows`，再用下方脚本验证像元。示例坐标随源码提供，归档数据需自行获取。

<details>
<summary>在本机使用浏览器界面</summary>

```bash
python webapp/app.py
```

打开 `http://127.0.0.1:5555`，填写 Earth Engine 项目，选择点位或格网、年份和输出位置。检查预检报告，再确认执行。

共享服务器应启用逐用户 OAuth，每人选择自己有权限的项目，避免设置全局项目回退。详见 [Web 部署](webapp/README.md)。

</details>

<a name="读取结果"></a>

## 脚本示例

### 从 Parquet 比较两年

在源码目录运行。把 `years` 设为本地成果包含的年份，首项作为基准。脚本逐点核对原生像元的 CRS 和中心，输出样点、基准年、比较年和余弦相似度。无法配对时输出 `nan`。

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

示例坐标对应的最低读数为 `demo_3 2017 2025 0.819`，最高为 `demo_4 2017 2025 0.970`。与[归档结果](#质量与时间序列)有差异时，核对源版本、像元中心和分片清单。[原生交付核验](tooling/diagnostics/native_delivery_20261101/README.md)记录了两种分片方式与格网读回的检查方法。

<details>
<summary>已有两份年度 Zarr，如何复算窗口相似度</summary>

这一步独立于点位下载。将路径换成两份同网格年度库，读取左上角的 16 × 16 像元。若两年在同一份 Zarr 中，可将 `a` 和 `b` 指向同一份库。`read_window` 的结束下标不包含在结果内。图示参考窗口输出 `256 256 0.949`，依次为有效配对数、总数和选中像元的分数。该像元中心为 (737085, 88495) m。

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

按坐标读取单点可用 `sample_at`，按样区批量读取可用 `sample_patches`。坐标需注明 CRS，跨年要固定窗口和波段顺序。详见[数据布局](docs/reference/data-layout.md)。

</details>

<a name="用智能体调度本地或-ssh-下载"></a>

## AI Agent

在源码目录中让智能体读取 [aef-grits-download](.agents/skills/aef-grits-download/SKILL.md)。技能随源码提供，单独安装 wheel 时需另取源码。智能体调用同一组 CLI。

> 使用 $aef-grits-download。先只读检查本地是否已有四个示例点 2017 和 2025 年的完整结果。若没有，仅在指定的新目录做离线预检。报告点数、年份、维度、预计分片和缺少的条件。不要登录、下载、覆盖或传输数据。

只读检查不写入成果，离线预检会写少量状态文件。执行前明确主机、输入、年份、预算和存储位置。SSH 还需指定别名和远端 Python 环境，成果默认留在远端。登录、删除及回传需另行确认。参见[命令与验收](.agents/skills/aef-grits-download/references/commands.md)和 [SSH 操作](.agents/skills/aef-grits-download/references/ssh.md)。

## 文档与引用

**[GRiTS 非商业软件许可 1.0](LICENSE)**　自有代码从本版（`0.2.1`）起免费用于非商业科研、教学和个人项目。**禁止商用及有偿交付**，包括高校承接的有偿委托项目、企业内部商业运营和收费 API。旧版及第三方材料保留原有条款。

- **建库与恢复**　[文档索引](docs/README.md) · [直接流式下载](docs/reference/direct-streaming.md) · [内存、并发与重试](docs/guides/resource-bounded-download.md) · [Linux 与 macOS](docs/guides/linux-macos-download.md)
- **数据核对**　[原生像元对齐](docs/validation/native-alignment-implementation-20261101.zh-CN.md) · [覆盖检查](docs/guides/aef-coverage-check.zh-CN.md) · [源码索引](docs/reference/source-map.md)
- **开发与反馈**　[跨平台验证](docs/validation/cross-platform-certification.md) · [CI 配置](.github/workflows/cross-platform.yml) · [贡献与公开范围](CONTRIBUTING.md) · [问题反馈](https://github.com/ottoKae/AEF-GRiTS/issues)。CI 目标为 Windows、Linux、macOS 的 Python 3.11 和 3.12。提交前移除私有路径、项目 ID 和凭据。
- **软件**　[AEF-GRiTS](https://github.com/ottoKae/AEF-GRiTS) 属于 [GRiTS Data Cubes](https://github.com/ottoKae/GRiTS_Data_Cubes_Agent/blob/main/README.zh-CN.md)。引用时注明使用的版本或提交。
- **模型论文**　[Brown、Kazmierski、Pasquarella 等（2025），AlphaEarth Foundations](https://arxiv.org/abs/2507.22291)。
- **数据和图件**　两幅图由归档的 [Google Satellite Embedding V1](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_SATELLITE_EMBEDDING_V1_ANNUAL) 计算或绘制，结构部分为示意。[数据使用与署名要求](https://developers.google.com/earth-engine/guides/aef_on_gcs_readme)采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，与软件许可分开处理。

The AlphaEarth Foundations Satellite Embedding dataset is produced by Google and Google DeepMind.
