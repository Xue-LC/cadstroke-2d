# CADStroke-2D：CAD 平面工程图高质量 PNG 笔画与构件数据集（V6）

> **状态：持续更新中（Actively Updating）**  
> 本仓库持续扩充真实、高质量、无水印、可复现的 CAD 平面工程图基础笔画、工程符号与完整构件素材，欢迎关注后续版本迭代。

[![License: GPL v2](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html)
[![Status](https://img.shields.io/badge/Status-%E6%8C%81%E7%BB%AD%E6%9B%B4%E6%96%B0%E4%B8%AD-brightgreen.svg)](#)
[![Images](https://img.shields.io/badge/Images-1%2C866%20PNGs-orange.svg)](#)
[![Categories](https://img.shields.io/badge/Categories-120%20Classes-purple.svg)](#)

---

## 一、项目简介

本项目是一个面向 **CAD 平面工程图理解与结构化解析（PNG 输入 → 结构化 JSON 输出）** 任务的开源高质量二维矢量栅格化数据集（当前版本 **V6**）。

数据集按“从基础几何到复杂语义”分为三个逻辑层级，全部图像均统一渲染为 **1024×1024 灰度黑线白底 PNG**（保持原始宽高比、抗锯齿、无水印、无无关文字与辅助线），并经过全库跨层级统一去重（SHA-256 + 旋转镜像不变相似度 + 多尺度轮廓比对）、跨类别语义冲突排查以及防数据泄漏的 `train / val / test` 组级划分：

| 层级 | 说明 | 图片数 | 独立模板数 | 类别数 | 占比 |
|---|---|---:|---:|---:|---:|
| **L1 基础笔画** | 基础线型、曲线、圆弧组合、相切相交、节点折线、材料剖面纹样、局部工程几何 | 229 | 225 | 25 | 12.3% |
| **L2 工程符号** | 建筑制图、电气照明、弱电安防、消防、暖通给排水、管道仪控、机械与电力符号 | 1,227 | 1,223 | 48 | 65.8% |
| **L3 完整构件** | 门窗楼梯、墙柱洞口、家具、厨卫设备、办公电器、车辆植物、工业设备平面轮廓 | 410 | 410 | 47 | 22.0% |
| **合计** | **全开源有效数据集（不含任何授权待核素材）** | **1,866** | **1,858** | **120** | **100.0%** |

- **数据划分（固定种子防泄漏）**：`train` **1,424** 张 / `val` **231** 张 / `test` **211** 张（同一模板及高相似度聚类绝不跨集）
- **授权子集分离**：全量开源集 `1,866` 张；若下游需避开 GPL-2.0 条款，可通过 `indexes/pairs_main.jsonl` 直接选用非 GPL 宽松授权子集（`968` 张）。

---

## 二、数据集目录结构

```text
.
├── README.md                     # 本说明文档
├── assets/                       # README 展示用分类与输入输出样例图
│   ├── sample_io_demo.png
│   ├── sample_L1_strokes.png
│   ├── sample_L2_symbols.png
│   └── sample_L3_components.png
├── dataset/                      # 核心数据集（1,866 张 PNG + 1,866 份同名 JSON）
│   ├── L1_基础笔画/
│   │   └── <类别名称>/
│   │       ├── L1_0001.png       # 1024×1024 灰度黑线白底图
│   │       └── L1_0001.json      # 同名极简训练标注
│   ├── L2_工程符号/
│   │   └── <类别名称>/
│   └── L3_完整构件/
│       └── <类别名称>/
├── indexes/                      # 开箱即用的 JSONL 索引与防泄漏划分
│   ├── train.jsonl               # 训练集（1,424）
│   ├── val.jsonl                 # 验证集（231）
│   ├── test.jsonl                # 测试集（211）
│   ├── pairs_open_all.jsonl      # 全量开源集（1,866）
│   ├── pairs_main.jsonl          # 仅宽松授权子集（968，不含 GPL-2.0）
│   ├── pairs_L1.jsonl            # L1 基础笔画索引（229）
│   ├── pairs_L2.jsonl            # L2 工程符号索引（1,227）
│   └── pairs_L3.jsonl            # L3 完整构件索引（410）
└── metadata/                     # 逐图完整元数据（来源、协议、模板 ID、几何特征与多尺度质检指标）
    ├── L1_0001.json
    └── ...
```

---

## 三、输入与输出格式示例

本数据集将**训练目标（简洁稳定）**与**素材元数据（丰富可追溯）**解耦：

- **输入（Input）**：单张 `1024×1024` 8-bit 灰度 PNG（纯白背景 `255`，黑色抗锯齿工程线条，前景居中且长边归一化至 `896px`）。
- **输出（Output）**：与 PNG 同目录同名的 `.json` 文件，仅包含统一类别名 `type` 与精确前景像素外接框 `bbox`（`[x_min, y_min, x_max, y_max]`）。

![输入与输出格式示例](assets/sample_io_demo.png)

### 同名标注文件（`dataset/L3_完整构件/单开门/L3_0344.json`）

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

### 对应元数据文件（`metadata/L3_0344.json`，按需读取）

```json
{
  "id": "L3_0344",
  "level": "L3",
  "domain": "建筑平面",
  "category": "单开门",
  "subtype": null,
  "source": "FloorPlanSVGSymbols",
  "license": "MIT (1337GameDev/FloorPlanSVGSymbols)",
  "template_id": "l3_0106b_002",
  "split": "train",
  "original_aspect": 1.0604,
  "foreground_bbox": [64, 89, 960, 934]
}
```

---

## 四、分类样例展示

### 1. L1 基础笔画（25 类 / 229 张）

覆盖工程制图常用基础线型、曲线与弧线组合、几何与相切相交关系、L/T/Y/X 节点折线、材料剖面填充纹样以及齿轮/螺纹/键槽/法兰/型钢等局部工程几何结构。

![L1 基础笔画样例](assets/sample_L1_strokes.png)

### 2. L2 工程符号（48 类 / 1,227 张）

覆盖建筑制图、电气照明、弱电安防、消防工程、暖通空调、给排水阀门、管道仪控、燃气供热、机械运动学与电力电子符号。

![L2 工程符号样例](assets/sample_L2_symbols.png)

### 3. L3 完整构件（47 类 / 410 张）

覆盖建筑门窗楼梯、墙体与柱洞口、住宅与办公家具、厨卫设备、交通车辆、景观植物，以及泵、压缩机、换热器、储罐、分离过滤等工业设备平面轮廓。

![L3 完整构件样例](assets/sample_L3_components.png)

---

## 五、引用数据集与上游来源说明

本数据集整合、清洗并重渲染自以下公开开源矢量库及参数化自绘笔画，**不包含任何版权不明或授权待核素材**（每张图片的精确上游路径与协议均记录在 `metadata/<id>.json` 中）：

| 上游数据集 / 来源 | 项目主页 / 依据 | 原开源协议 | 收录数量 | 主要覆盖层级 |
|---|---|---|---:|---|
| **LibreCAD Parts Library**（`LibreCAD_Engineering` / `LibreCAD_Plan`） | [LibreCAD/LibreCAD](https://github.com/LibreCAD/LibreCAD) | **GPL-2.0** | 898 | L2（电力/机械/流程/暖通给排水）、L3（建筑门窗家具） |
| **diagrams.net / draw.io Stencils & Shapes**（`floorplan` / `mxFloorplan` / `pid`） | [jgraph/drawio](https://github.com/jgraph/drawio) | **Apache-2.0** | 319 | L3（门窗楼梯/家具/厨卫/工业设备）、L2（阀门与管网仪控） |
| **QCAD Architecture Library**（含 `Plants` / `Ventilation` / `Heating` / `Interior` / `Electrics`） | [QCAD Part Libraries](https://qcad.org/en/component/content/article/78-qcad/111-qcad-add-ons) / [PDM 1.0](https://creativecommons.org/publicdomain/mark/1.0/) | **Public Domain Mark 1.0** | 266 | L2（建筑电气/暖通/消防）、L3（厨卫/家具/树冠） |
| **ArcadaPlanner**（2D Architectural Floorplan SVGs） | [fedepaj/arcada-planner](https://github.com/fedepaj/arcada-planner) | **MIT** | 46 | L3（汽车/转角楼梯/浴缸/卫浴家具/植物） |
| **FloorPlanSVGSymbols** | [1337GameDev/FloorPlanSVGSymbols](https://github.com/1337GameDev/FloorPlanSVGSymbols) | **MIT** | 45 | L3（建筑门窗家具卫浴）、L2（电气暖通符号） |
| **ParametricPrimitives & StdPrimitivesAndSymbols**（本项目自绘） | 本项目参数化矢量生成与参考制图风格自绘 | **CC0-1.0** | 292 | L1（基础笔画/曲线/纹样/局部几何）、L2（通用制图符号）、L3（柱/墙/洞口） |

> **说明**：  
> 1. `QCAD_Architecture` 严格按原始标注记为 **Public Domain Mark 1.0**（与 CC0-1.0 区分）。  
> 2. 本项目自绘的 `ParametricPrimitives` 与 `StdPrimitivesAndSymbols` 为参数化基础图形与参考常见制图风格绘制，**不冒充真实工程图纸扫描件**，亦未逐条核对正式国标/ISO 标准条文。

---

## 六、开源协议（License）

由于本仓库全量合集包含来自 **LibreCAD** 的 **GPL-2.0** 素材，为确保整体合规并遵循最高（最严格）的传染性开源条款，**本仓库整体对外以 [GNU General Public License v2.0 (GPL-2.0)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html) 协议发布**，同时在 `metadata/` 中完整保留每一条上游素材的原始来源与协议声明。

- 使用全量数据集（`indexes/pairs_open_all.jsonl`、`train.jsonl`、`val.jsonl`、`test.jsonl`）时，请遵守 **GPL-2.0** 协议要求并保留上游署名；
- 若仅需非 GPL 宽松授权素材，可直接读取 `indexes/pairs_main.jsonl`（968 张，全部为 Public Domain Mark 1.0 / CC0-1.0 / MIT / Apache-2.0 来源）。
