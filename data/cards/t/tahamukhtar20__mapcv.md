# tahamukhtar20/mapcv

⭐ 15 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tahamukhtar20/mapcv) · [官网](https://tahamukhtar20.github.io/mapcv/) · 个人维护

**从影像与标签快速生成可训练的遥感数据集**

面向遥感/计算机视觉的 Python 库与 CLI，聚焦数据集构建环节：读取多源影像（XYZ 瓦片、GeoTIFF/COG、Sentinel-2、Google Earth Engine）与多格式标签（GeoJSON、Shapefile、GeoParquet 等），按 YAML 配置切片、栅格化标签、生成防泄漏划分与 manifest，并导出至 Hugging Face Parquet、WebDataset、Zarr、TerraTorch 供 PyTorch 加载。支持中断续跑、内存受限处理任意大小区域。另提供 MCP 服务器供 AI agent 以只读方式检视和生成数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 一份配置完成取图、栅格化、切片、划分全流程
- 多源影像（XYZ/GeoTIFF/COG/Sentinel-2/Earth Engine）与多格式标签支持
- 导出 Hugging Face Parquet、WebDataset、Zarr、TerraTorch，附 PyTorch Dataset
- 提供 MCP 服务器供 Claude Code/Cursor 等 agent 调用

## 适用场景

- 为语义分割、目标检测等任务快速构建遥感训练数据
- 整合多来源影像与 OpenStreetMap 等标签到同一网格
- 生成 Hugging Face 数据集卡并做校验与统计

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L43: Building a machine-learning dataset from geospatial data usually means a one-off script: fetch or read imagery, bur
> L47: - **Tasks:** semantic segmentation, object detection (COCO/YOLO), instance segmentation (COCO RLE), patch classific
> L116: `pip install "mapcv[mcp]"` adds `mapcv mcp`, an MCP server that lets Claude Code, Claude Desktop, Cursor or VS Cod

## 星数曲线

```mermaid
xychart-beta
    title "tahamukhtar20/mapcv 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d43d39f56277` · [字段定义](../../DATASET.md)*
