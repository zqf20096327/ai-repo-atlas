# calebevans/mulder

⭐ 111 · Python · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/calebevans/mulder) · 个人维护

**自动化数字取证与应急响应调查的 Agent 管线**

Mulder 读取磁盘镜像、内存转储、PCAP 和事件日志等取证证据，运行五阶段自主调查（编目、提取、跨系统分析、对抗性替代叙事、报告），阶段间设置质量门。全部 140+ 工具调用经类型化 MCP 接口，禁用 shell 与内置工具；append-only 审计日志在 API 边界校验 evidence_refs，结构性阻止伪造证据引用的报告。输出含 MITRE ATT&CK 映射的 Markdown/HTML 报告、FTS5 案例数据库、STIX 2.1 IOC 导出。可通过 pipx/uv 安装或 Docker 运行，也可作为 MCP server 接入。README 展示了三款模型在 NIST CFReDS 案例上的评分结果，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五阶段调查管线与对抗性『替代叙事』自审阶段
- 全 MCP 类型化工具调用，禁用 shell 与网络访问，append-only 审计日志校验证据引用
- 集成 35+ 开源取证工具（Volatility 3、Sleuthkit、EZ Tools、Zeek 等）
- 支持多模型分配三个 pipeline 角色以做成本优化

## 适用场景

- 对磁盘镜像、内存转储、PCAP 证据做自动化事件调查
- 生成带 MITRE ATT&CK 映射与 IOC 导出的事件报告
- 威胁狩猎中跨系统关联事件并识别覆盖缺口
- 作为 MCP server 为 Claude Desktop 等提供取证工具

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6: Mulder takes a directory of forensic evidence (disk images, memory dumps, PCAPs, event logs) and runs a five-phase a
> L32: Each investigation runs through five phases with quality gates between them. Phases 2-4 use a plan-and-execute pipe
> L46: **Anti-hallucination at the API boundary.** Every finding must cite `evidence_refs` that are real `tool_call_id` va

## 星数曲线

```mermaid
xychart-beta
    title "calebevans/mulder 星数(近 14 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28"]
    y-axis "stars" 92 --> 112
    line [95, 96, 97, 98, 93, 102, 103, 106, 107, 108, 109, 110, 111, 111]
```

2026-10-26 95 → 2026-11-28 111（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f34653ed2b49` · [字段定义](../../DATASET.md)*
