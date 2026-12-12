# shokribardiya/Oblivions-Orbital-5.3-V3

⭐ 5 · Python · BSL-1.0 · 推送 2026-11-18 · [GitHub](https://github.com/shokribardiya/Oblivions-Orbital-5.3-V3) · [官网](https://shokribardiya.github.io/Oblivions0.github.io/) · 个人维护 · 中文 README

**单文件本地数据知识图谱与分析工作台，含可选本地模型 agent**

本地优先的单文件 Python 应用，集成三个工作区：Orbital Core 提供 SQLite 知识图谱、文档摄取、代码智能与认证审计；UMBRA 覆盖数据集导入（CSV/JSON/JSONL）、画像、本体与实体管理、图分析、TF-IDF 检索与只读 SQL 分析；Web/GOTHAM 为限定域名的暴露检测与威胁情报工作区，含爬取、泄露模式检测、报告导出与 Rasht 地理图集。本地 LM Studio 端点为可选集成，非 LLM 功能在其缺失时仍可运行。通过 python 命令启动本地 Web 界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSL-1.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三合一工作区：知识图谱、数据智能（UMBRA）与威胁情报（GOTHAM）
- UMBRA 流水线：摄取→画像→本体→实体→图→检索→分析→证据追踪
- 可选接入本地 LM Studio OpenAI 兼容端点做模型辅助分析与工具调用
- 默认绑定 127.0.0.1，数据存于本地 SQLite 与文件

## 适用场景

- 把 CSV/JSON 数据导入本地知识图谱并做图搜索与路径分析
- 在授权范围内检测自有域名上的暴露凭据与敏感数据并生成报告
- 无网络环境下做本地数据画像、统计与只读 SQL 分析

## 场景标签

`数据分析` `知识图谱` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L11: Oblivion Orbital 5.3 is a single-file, local-first Python application that brings together a knowledge-graph worksp
> L68: - Connecting optionally to a local LM Studio OpenAI-compatible endpoint for model-assisted analysis and tool use.
> L211: LM Studio is optional. Core data ingestion, storage and non-LLM analysis functions are designed to remain availabl

## 星数曲线

```mermaid
xychart-beta
    title "shokribardiya/Oblivions-Orbital-5.3-V3 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-12"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-05 5 → 2026-12-12 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a5f16b22d7f4` · [字段定义](../../DATASET.md)*
