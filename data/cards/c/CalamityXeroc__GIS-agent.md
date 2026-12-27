# CalamityXeroc/GIS-agent

⭐ 47 · Python · 推送 2026-12-26 · [GitHub](https://github.com/CalamityXeroc/GIS-agent) · [官网](https://www.bst-note.top/gis-agent) · 个人维护 · 中文 README

**面向 GIS 工作者的自然语言地理空间智能体框架**

基于 OpenGeo 零授权地理栈（可选 ArcGIS Pro 3.7 商业后端）的开源 GIS 任务求解平台：执行前空间数据体检、有界观察-决策-执行循环、6 族 19 个确定性专家原语、双后端出版级制图，将自然语言指令转为数据处理与地图成果（.aprx 等）。配强制验收硬门禁、配方沉淀（giscli distill）、断点续跑与本机 Web GIS 工作台。提供 giscli CLI 与安装脚本，Python ≥ 3.10，无 ArcGIS Pro 机器可全链路运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 零授权全链路：无 ArcGIS Pro 经 FastGeo 地理栈跑通数据处理、原语与制图
- 6 族 19 个确定性 GIS 专家原语与 47 个内置配方、11 个工作流模板
- 执行前空间数据体检 + 5 类守恒硬门禁 + provenance 溯源
- 三车道 --profile 算力档位与 model_proof 审计

## 适用场景

- 用自然语言让 Agent 合并图层、做流域分析并导出专题地图
- 在中国 CRS/GCJ-02 数据上做坐标系纠偏与守恒校验
- 在无 ArcGIS Pro 授权的机器上跑 GIS 处理与制图全流程
- 沉淀成功运行配方供后续任务复用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: 面向 **OpenGeo 零授权地理栈（Windows / Linux / macOS）** 与 **ArcGIS Pro（Windows 可选商业后端）** 的通用 GIS 任务求解平台（Harness v2）。
> L5: - **零授权全链路开箱可用**：无 ArcGIS Pro 机器通过 `python install.py --geo`（或 `pip install -e ".[primitives,cartography]"`）即可运行 Fas
> L69: - 有界观察-决策-执行循环，原生 tool calling（不支持的模型自动降级 JSON 协议）

## 星数曲线

```mermaid
xychart-beta
    title "CalamityXeroc/GIS-agent 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-10", "2026-12-27"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-11-28 45 → 2026-12-27 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `701475b10668` · [字段定义](../../DATASET.md)*
