# iamtekson/GeoAgent

⭐ 52 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/iamtekson/GeoAgent) · [官网](https://plugins.qgis.org/plugins/geo_agent/) · 个人维护

**QGIS 插件：用自然语言执行地理空间分析流程**

GeoAgent 是一个 QGIS 插件，用户以自然语言下达指令，插件自动选择 QGIS 算法、填写参数并执行，结果叠加到地图。支持两种模式：General 模式管理图层与数据，Processing 模式调用 Processing Toolbox 中的算法（native/GDAL/GRASS）并支持多步骤链式执行；运行过程可导出为 QGIS 模型（.model3）复用。LLM 后端可选 Ollama（本地免费）或 OpenAI/Gemini/Anthropic（需 API key），Logs 面板记录每步参数与 token 消耗。需通过 QGIS 插件仓库安装，并提供依赖检查/安装功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言驱动的地理处理链：自动选择算法并填充参数
- 支持 Processing Toolbox 全部算法（native、GDAL、GRASS）多步链式调用
- LLM 后端可选：Ollama 本地免费，或 OpenAI/Gemini/Anthropic
- 运行记录导出为 QGIS 模型（.model3）以便在其他数据上重跑

## 适用场景

- 用一句自然语言完成缓冲区、裁剪、坡度计算等链式分析
- 从 STAC 目录拉取 Sentinel-2、Landsat 等卫星影像和 DEM 数据
- 把交互式分析流程固化成 QGIS 模型供他人复用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: GeoAgent is a QGIS plugin for geospatial analysis in plain language. Ask it to load data, explore your layers, or ru
> L17: - **Your choice of LLM** — Ollama (local and free), OpenAI, Google Gemini, or Anthropic Claude.

## 星数曲线

```mermaid
xychart-beta
    title "iamtekson/GeoAgent 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-23"]
    y-axis "stars" 47 --> 53
    line [48, 49, 50, 51, 52, 52]
```

2026-11-24 48 → 2026-12-23 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3f4b1c8fcc95` · [字段定义](../../DATASET.md)*
