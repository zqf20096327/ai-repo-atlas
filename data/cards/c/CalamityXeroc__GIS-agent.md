# CalamityXeroc/GIS-agent

⭐ 47 · Python · 推送 2026-12-28 · [GitHub](https://github.com/CalamityXeroc/GIS-agent) · [官网](https://www.bst-note.top/gis-agent) · 个人维护 · 中文 README

**自然语言驱动 GIS 任务的开源智能体框架，产出可验收地图与分析成果**

面向 GIS 工作者与开发者的任务求解平台：以单一有界「观察-决策-执行」循环为核心，内置执行前空间数据体检、19 个确定性专家原语、无头出版级制图与物理守恒/血缘溯源硬门禁，把自然语言指令转化为数据处理、专题图、离线成果包或可编辑 .aprx。支持零 ArcGIS Pro 授权的 OpenGeo/GDAL 路径与可选 ArcGIS Pro 商业后端双轨运行，提供三车道算力档位、断点续跑、配方沉淀与本机 Web GIS 工作台；仍处于 v0.9.x 快速迭代阶段。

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

- 有界 agent 循环 + 强制验收门禁（completed ≠ 过验收），含溯源 provenance.json
- 6 族 19 个确定性 GIS 专家原语与 47 个配方、11 个工作流模板
- 零 ArcGIS Pro 机器经 python install.py --geo 即可全链路离线运行
- 本机 Web GIS 工作台：目录树、图层栈、栅格拉伸与符号化、属性表

## 适用场景

- 用自然语言完成数据处理、流域分析、可达性计算等 GIS 任务
- 无 ArcGIS Pro 授权的机器上跑通制图与空间分析流程
- 产出带溯源卡与合规提示的离线成果包用于交付或审图
- 通过 MCP 在 Claude Desktop / Cursor 等客户端中接入 GIS 工具

## 场景标签

`Agent 框架` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L1: # GIS Task CLI (GISagent)
> L41: 单一引擎（Harness v2）：**执行前空间数据体检 + 有界观察-决策-执行循环 + 确定性专家原语/制图闭环 + 物理守恒与溯源门禁**。
> L69: - **分层工具面（P1-0 瘦身）**：全量内置 **22 个工具**；默认启用 `slim` 精简核心面并按工作区特征条件挂入工具，大幅压低首轮提示词与 schema 占用，可通过 `GIS_AGENT_TOOL_SURFAC

## 星数曲线

```mermaid
xychart-beta
    title "CalamityXeroc/GIS-agent 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2027-01-01"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-12-02 45 → 2027-01-01 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3c6043187671` · [字段定义](../../DATASET.md)*
