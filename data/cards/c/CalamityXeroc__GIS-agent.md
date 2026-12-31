# CalamityXeroc/GIS-agent

⭐ 47 · Python · 推送 2026-12-28 · [GitHub](https://github.com/CalamityXeroc/GIS-agent) · [官网](https://www.bst-note.top/gis-agent) · 个人维护 · 中文 README

**给 GIS 用户：自然语言驱动的地理空间智能体框架**

基于「观察-决策-执行」有界循环的 GIS 任务求解平台，v0.9.0。无需 ArcGIS Pro 授权即可通过内置 OpenGeo/GDAL 地理栈运行：执行前空间数据体检、19 个确定性专家原语、无头出版级制图、物理守恒与血缘溯源硬门禁、离线成果包导出，ArcGIS Pro 作为可选后端交付 .aprx。提供 CLI 交互会话、本机 Web GIS 工作台与 6 工具 MCP 服务端，支持配方沉淀、断点续跑与三车道算力档位。默认中文交互，面向中国 GIS 用户。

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

- 零授权离线运行：无 API Key、无 ArcGIS Pro 也可全链路跑通
- 模块 B 物理守恒与血缘溯源硬门禁（0 LLM token 确定性核验）
- 6 族 19 个确定性 GIS 专家原语与 47 个内置配方、11 个工作流模板
- 双后端制图：无头 Python 出版级出图 + ArcGIS Pro 可编辑 .aprx 交付

## 适用场景

- 自然语言下指令完成数据处理、空间分析与制图导出
- 无 ArcGIS Pro 授权的机器上跑 GIS 分析流程
- 通过 MCP 把 GIS 工具接入 Claude Desktop / Cursor 等客户端
- 社区适老化覆盖、15 分钟可达性、内涝分析等预制模板场景

## 场景标签

`Agent 框架` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L41: 单一引擎（Harness v2）：**执行前空间数据体检 + 有界观察-决策-执行循环 + 确定性专家原语/制图闭环 + 物理守恒与溯源门禁**。
> L9: - **零授权全链路开箱可用**：无 ArcGIS Pro 机器通过 `python install.py --geo`（或 `pip install -e ".[primitives,cartography]"`）即可运行 Fas
> L85: - **模块 D（`cartography/`，双后端出版级制图）**：支持 **无头 Python 后端（`render_py.py`，零 ArcGIS Pro 依赖）** 与 **ArcGIS Pro 后端（`apply.py

## 星数曲线

```mermaid
xychart-beta
    title "CalamityXeroc/GIS-agent 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-10", "2026-12-31"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-12-01 45 → 2026-12-31 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `2385728c1079` · [字段定义](../../DATASET.md)*
