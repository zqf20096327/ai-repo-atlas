# ThreatRecall/zettelforge

⭐ 73 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ThreatRecall/zettelforge) · [官网](https://docs.threatrecall.ai/) · 组织维护

**面向 CTI 分析团队的 agentic 记忆系统：提取威胁情报并建知识图谱供检索**

以 Python 库形式运行的进程内记忆系统：从分析笔记与威胁报告中提取 CVE、威胁行为者、IOC 与 ATT&CK 技术，解析 106 条内置 MITRE/MISP 别名，构建带时间有效性校验的 STIX 2.1 知识图谱，并通过向量+图+BFTS5 BM25 三路混合检索返回历史调查记录；合成回答带 TLP 2.0 标注与云端外发防护，默认无需 API key 与云服务，模型预载后可离线运行。可通过 MCP server 接入 Claude Code，或作为 LangChain agent 的记忆层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 类实体抽取与去混淆 IOC refanging，106 条内置威胁行为者别名映射
- 三路混合检索（fastembed 向量 + 图遍历 + SQLite FTS5 BM25）按 5 类意图加权
- TLP 2.0 读过滤与 fail-closed 云端 LLM 外发守卫
- 零配置 SQLite 存储，可选 Neo4j 路径查询后端

## 适用场景

- 新分析师接手时用自然语言检索团队历史调查记录
- 从威胁报告中自动构建 STIX 知识图谱并解析 APT 别名
- 在气隙主机上离线运行 CTI 记忆检索与合成
- 通过 MCP 给 Claude Code 或 LangChain agent 提供 CTI 记忆

## 场景标签

`知识图谱` `RAG` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L7: It extracts CVEs, threat actors, IOCs, and ATT&CK techniques from analyst notes and threat reports, resolves aliases
> L41: ZettelForge was built for analysts who think in threat graphs. It extracts CVEs, threat actors, IOCs (including def

## 星数曲线

```mermaid
xychart-beta
    title "ThreatRecall/zettelforge 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17"]
    y-axis "stars" 66 --> 74
    line [68, 67, 68, 69, 70, 71, 72, 73, 73]
```

2026-11-18 68 → 2026-12-17 73（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `16c0b6d3772f` · [字段定义](../../DATASET.md)*
