# Sudhendra/pretrain-index

⭐ 471 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Sudhendra/pretrain-index) · [官网](https://pretrain-index.pages.dev) · 个人维护 · 中文 README

**面向 agent 的基础模型预训练知识库与轻量图谱索引**

以 Markdown 为核心的基础模型预训练技术索引：收录 354 条一手来源技术规格、1,450 条类型化图谱边、24 个前沿实验室档案（含加速器集群与互连拓扑）、39 个端到端里程碑配方、14 个工程排障手册，全部 1,104 条来源经在线验证。内置 SQLite FTS5 REST API、Scalar 文档、本地 CLI，以及提供 13 个只读工具的 MCP 服务器（stdio 与远程 HTTP），供 agent 检索查询。需 Node.js 22.12+，无原生编译依赖，可部署至 Cloudflare Pages。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 354 条技术规格全部引用可验证一手来源，附 T1–T5 证据分级
- 类型化轻量图谱支持子毫秒级技术栈冲突检查与谱系追溯
- MCP 服务器提供 13 个只读工具（搜索、栈检查、谱系追踪、症状诊断等）
- 编译为约 506 KB 单一 edge bundle，零外部数据库依赖

## 适用场景

- 让编码 agent 通过 MCP 检索预训练技术与配方
- 查证某条训练技巧在不同规模下的证据等级与来源
- 排查训练症状（如 loss spike）并参考工程手册

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: A Markdown-first, agent-optimized index and lite-graph of foundation model pre-training techniques—from classic foun
> L9: - **354** primary-source pre-training technique specs (clean-room prose, code-vs-paper gotchas, knobs, 100-step smok
> L33: - **Agent-native speed:** Static `/api/v1/manifest.json`, `/api/v1/index.jsonl`, `/api/v1/graph.json`, `/llms.txt`,


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0a2d1ac40466` · [字段定义](../../DATASET.md)*
