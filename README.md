# CADStroke-2D：CAD 平面工程图高质量 PNG 笔画与构件数据集（V7）

> **状态：持续更新中（Actively Updating）**  
> 本仓库持续扩充真实、高质量、无水印、可复现的 CAD 平面工程图基础笔画、工程符号、完整构件与多构件组合画布，欢迎关注后续版本迭代。

[![License: GPL v2](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html)
[![Status](https://img.shields.io/badge/Status-%E6%8C%81%E7%BB%AD%E6%9B%B4%E6%96%B0%E4%B8%AD-brightgreen.svg)](#)
[![Master PNGs](https://img.shields.io/badge/Master%20PNGs-2,055-orange.svg)](#)
[![Multi-Object Scenes](https://img.shields.io/badge/V7--Scene-750%20Scenes-teal.svg)](#)
[![Categories](https://img.shields.io/badge/Categories-129%20Classes-purple.svg)](#)

---

## 一、项目简介

**CADStroke-2D** 是一个面向 **CAD 平面工程图理解与结构化解析（PNG 输入 → 结构化 JSON 输出）** 任务的开源高质量二维矢量栅格化数据集（当前版本 **V7**）。

相比 V6，**V7** 重点完成三大升级：
1. **L3 完整构件突破 570+**：新增 `FloorPlanner (CC0-1.0)`、`OpenCalque (MIT)` 与 `DrawIO P&ID Misc (Apache-2.0)`，L3 独立模板由 410 张扩充至 **573 张（占比 27.9%）**，大幅补齐车辆（20+ 种）、电梯、洗衣机/烘干机/洗碗机/热水器/抽油烟机、厨卫柜架、无障碍设施及工业加工/输送设备。
2. **新增防泄漏多构件组合集（V7-Scene）**：在单图独立母版之外，新增 **750 张**（`train=600 / val=75 / test=75`）干净无噪声、无重叠、多尺度、多朝向的 `1024×1024` 多目标平面组合画布（严格仅使用同划分母版合成，**零跨集泄漏**，不计入独立模板数）。
3. **质检与标注精细化**：修复 V6 抽检瑕疵（`H010` 归回剖面纹样、移除含 `"WH"` 文字的旧热水器图块），并在全部 `metadata/` 中新增平均线宽指标（`mean_stroke_width_px` / `stroke_width_bucket`）。

### 单图独立母版统计（`dataset/`）

| 层级 | 说明 | 母版数量 | 独立模板数 | 类别数 | 占比 |
|---|---|---:|---:|---:|---:|
| **L1 基础笔画** | 基础线型、曲线、圆弧组合、相切相交、节点折线、材料剖面纹样、局部工程几何 | 229 | 226 | 25 | 11.1% |
| **L2 工程符号** | 建筑制图、电气照明、弱电安防、消防、暖通给排水、管道仪控、机械与电力符号 | 1,253 | 1,249 | 48 | 61.0% |
| **L3 完整构件** | 门窗楼梯电梯、家具柜架、厨卫家电、车辆充电桩、景观植物、工业设备平面轮廓 | 573 | 573 | 56 | 27.9% |
| **合计** | **全开源有效单图母版（不含任何授权待核素材）** | **2,055** | **2,048** | **129** | **100.0%** |

- **单图母版防泄漏划分（固定种子 `seed=2027`）**：`train` **1,618** / `val` **222** / `test` **215**（同一模板及 D4≥0.90 高相似聚类绝不跨集）
- **多构件组合派生集（`scenes/`，不计入独立模板数）**：`train` **600** / `val` **75** / `test` **75**（共 750 张多目标场景，零跨集泄漏、零重叠框）
- **授权子集分离**：宽松授权子集 `indexes/pairs_main.jsonl` 共 **1,158** 张（占比 56.4%，完全不含 GPL-2.0）；GPL-2.0 扩充库共 **897** 张。

---

## 二、数据集目录结构

```text
.
├── README.md                     # 本说明文档
├── LICENSE                       # GPL-2.0 整体协议声明
├── assets/                       # README 展示用样例图
│   ├── sample_io_demo.png
│   ├── sample_L1_strokes.png
│   ├── sample_L2_symbols.png
│   ├── sample_L3_components.png
│   └── sample_V7_scenes.png
├── dataset/                      # 核心单图母版（2,055 张 1024×1024 灰度 PNG + 同名 JSON）
│   ├── L1_基础笔画/<类别>/<id>.png & .json
│   ├── L2_工程符号/<类别>/<id>.png & .json
│   └── L3_完整构件/<类别>/<id>.png & .json
├── scenes/                       # V7-Scene 多构件无重叠组合画布（派生集，不计入独立模板数）
│   ├── train/                    # 600 张多目标组合图 + 同名多目标 JSON
│   ├── val/                      # 75 张
│   └── test/                     # 75 张
├── indexes/                      # 开箱即用的 JSONL 索引与防泄漏划分
│   ├── train.jsonl / val.jsonl / test.jsonl
│   ├── pairs_open_all.jsonl      # 全量开源单图集（2,055）
│   ├── pairs_main.jsonl          # 仅宽松授权单图子集（1,158，不含 GPL-2.0）
│   ├── pairs_L1.jsonl / pairs_L2.jsonl / pairs_L3.jsonl
│   └── scenes_train.jsonl / scenes_val.jsonl / scenes_test.jsonl
└── metadata/                     # 逐图完整元数据（来源、协议、模板 ID、平均线宽与多尺度质检）
    └── <id>.json
```

---

## 三、输入与输出格式示例

本数据集将**训练目标（简洁稳定）**与**素材元数据（丰富可追溯）**解耦：

- **输入（Input）**：`1024×1024` 8-bit 灰度 PNG（纯白背景 `255`，黑色抗锯齿工程线条）。
- **输出（Output）**：同名 `.json` 文件，统一采用 `objects` 列表格式（单图母版含 1 个对象，多构件组合图 `scenes/` 含 3～8 个无重叠对象），精确标注类别 `type` 与像素级前景外接框 `bbox`（`[x_min, y_min, x_max, y_max]`）。

![输入与输出格式示例](assets/sample_io_demo.png)

### 单图母版输出示例（`dataset/L3_完整构件/单开门/L3_0496.json`）

```json
{
  "objects": [
    {
      "type": "单开门",
      "bbox": [64, 89, 960, 934]
    }
  ]
}
```

### V7-Scene 多构件组合画布示例（`scenes/val/SC_val_0001.json` 节选）

![V7-Scene 多构件组合画布示例](assets/sample_V7_scenes.png)

```json
{
  "objects": [
    {
      "type": "开关符号",
      "bbox": [
        398,
        82,
        553,
        165
      ]
    },
    {
      "type": "机械运动学符号",
      "bbox": [
        114,
        127,
        179,
        270
      ]
    },
    {
      "type": "暖通空调符号",
      "bbox": [
        680,
        234,
        758,
        376
      ]
    }
  ]
}
```

---

## 四、分类样例展示

### 1. L1 基础笔画（25 类 / 229 张）

![L1 基础笔画样例](assets/sample_L1_strokes.png)

### 2. L2 工程符号（48 类 / 1,253 张）

![L2 工程符号样例](assets/sample_L2_symbols.png)

### 3. L3 完整构件（56 类 / 573 张）

![L3 完整构件样例](assets/sample_L3_components.png)

---

## 五、引用数据集与上游来源说明

本数据集整合、清洗并重渲染自以下公开开源矢量库及参数化自绘笔画，**不包含任何版权不明或授权待核素材**（每张图片的精确上游路径与协议均记录在 `metadata/<id>.json` 中）：

| 上游数据集 / 来源 | 项目主页 / 依据 | 原开源协议 | 收录数量 | 主要覆盖层级 |
|---|---|---|---:|---|
| **LibreCAD Parts Library**（`LibreCAD_Engineering` / `LibreCAD_Plan`） | [LibreCAD/LibreCAD](https://github.com/LibreCAD/LibreCAD) | **GPL-2.0** | 897 | L2（电力/机械/流程/暖通给排水）、L3（建筑门窗家具） |
| **diagrams.net / draw.io Stencils & Shapes**（`floorplan` / `mxFloorplan` / `pid`） | [jgraph/drawio](https://github.com/jgraph/drawio) | **Apache-2.0** | 382 | L3（门窗楼梯/家具/厨卫/工业与输送设备）、L2（阀门与管网仪控） |
| **QCAD Architecture Library** | [QCAD Part Libraries](https://qcad.org/en/component/content/article/78-qcad/111-qcad-add-ons) / [PDM 1.0](https://creativecommons.org/publicdomain/mark/1.0/) | **Public Domain Mark 1.0** | 265 | L2（建筑电气/暖通/消防）、L3（厨卫/家具/树冠） |
| **FloorPlanner Furnishings Library**（V7 新增） | [pjm4github/FloorPlanner](https://github.com/pjm4github/FloorPlanner) | **CC0-1.0** | 107 | L3（车辆/电梯/家电/柜架/卫浴/加工设备）、L2（配电/灯具） |
| **ArcadaPlanner**（2D Architectural Floorplan SVGs） | [fedepaj/arcada-planner](https://github.com/fedepaj/arcada-planner) | **MIT** | 46 | L3（汽车/转角楼梯/浴缸/卫浴家具/植物） |
| **FloorPlanSVGSymbols** | [1337GameDev/FloorPlanSVGSymbols](https://github.com/1337GameDev/FloorPlanSVGSymbols) | **MIT** | 44 | L3（建筑门窗家具卫浴）、L2（电气暖通符号） |
| **OpenCalque Warehouse Extensions**（V7 新增） | [laurent512/opencalque](https://github.com/laurent512/opencalque) | **MIT** | 22 | L3（汽车/乔木灌木/餐桌书架）、L2（欧标建筑电气/烟感/暖通） |
| **ParametricPrimitives & StdPrimitivesAndSymbols**（本项目自绘） | 本项目参数化矢量生成与参考制图风格自绘 | **CC0-1.0** | 292 | L1（基础笔画/曲线/纹样/局部几何）、L2（通用制图符号）、L3（柱/墙/洞口） |

> **说明**：  
> 1. `QCAD_Architecture` 严格按原始标注记为 **Public Domain Mark 1.0**（与 CC0-1.0 区分）。  
> 2. `ParametricPrimitives` 与 `StdPrimitivesAndSymbols` 为参数化基础图形与参考常见制图风格绘制，**不冒充真实工程图纸扫描件**，亦未逐条核对正式国标/ISO 标准条文。

---

## 六、开源协议（License）

由于本仓库全量合集包含来自 **LibreCAD** 的 **GPL-2.0** 素材，为确保整体合规并遵循最高（最严格）的传染性开源条款，**本仓库整体对外以 [GNU General Public License v2.0 (GPL-2.0)](LICENSE) 协议发布**，同时在 `metadata/` 中完整保留每一条上游素材的原始来源与协议声明。

- 使用全量数据集（`indexes/pairs_open_all.jsonl`、`train.jsonl`、`val.jsonl`、`test.jsonl`、`scenes_*.jsonl`）时，请遵守 **GPL-2.0** 协议要求并保留上游署名；
- 若仅需非 GPL 宽松授权素材，可直接读取 `indexes/pairs_main.jsonl`（**1,158** 张，全部为 Public Domain Mark 1.0 / CC0-1.0 / MIT / Apache-2.0 来源）。
