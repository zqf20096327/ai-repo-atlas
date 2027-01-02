# NVIDIA/GeoNeMo

⭐ 388 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/NVIDIA/GeoNeMo) · [官网](https://nvidia.github.io/GeoNeMo/) · 组织维护

**把通用 AI agent 武装为地理空间 agent 的工具包**

NVIDIA 的 GeoNeMo Toolkit 为通用 AI agent 提供地理空间技能、知识、工具与 agent 设计：技能经 MCP 加载，知识层提供时空检索、地图图层与嵌入检索，agent 通过 Geospatial Knowledge Base (GKB) 发布带证据的发现并互相通知；GPU 工具以持久化作业运行并做 GPU 时间分片。接入方式含 MCP server、Python 客户端与 REST API。教程运行于单块 NVIDIA GPU，要求 CUDA 13 驱动、Docker 与 NVIDIA Container Toolkit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能经 MCP 加载，含时空检索、地图图层与嵌入检索的知识目录
- 多 agent 通过 GKB 发布/读取带证据的发现并感知变更
- GPU 加速工具以持久化作业运行，带准入控制与 GPU 时间分片
- 提供 MCP server、Python 客户端与 REST API 四类接入接口

## 适用场景

- 让已有的 agent harness（如 Codex/Cursor/Claude Code）调用地理空间工具
- 从卫星影像中检索相似目标并记录为带证据的发现
- 多 agent 协作共享地理空间知识库与报告

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: The GeoNeMo Toolkit turns general-purpose AI agents into Geospatial Agents. It gives them
> L36: |**Skills**|Procedures that teach an agent to navigate large data corpora with complex analytical tools, loaded ove
> L66: |MCP server|An agent harness such as Codex, Cursor or Claude Code calls tools|MCP|

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/GeoNeMo 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 76 --> 414
    line [104, 172, 205, 233, 242, 269, 293, 305, 309, 311, 314, 322, 323, 327, 329, 332, 331, 335, 340, 344, 349, 353, 358, 376, 386, 386]
```

2026-12-03 104 → 2027-01-02 386（+282）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0d9b909f9f07` · [字段定义](../../DATASET.md)*
