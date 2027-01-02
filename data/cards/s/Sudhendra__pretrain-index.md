# Sudhendra/pretrain-index

⭐ 1,844 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Sudhendra/pretrain-index) · [官网](https://pretrainindex.org) · 个人维护

**给研究者/工程师的基础模型预训练技术知识库与图谱**

以 Markdown 为核心的基础模型预训练技术索引与轻量图谱，收录约 360 个技术条目、1,480 条类型化图边、25 个前沿实验室档案与 39 个端到端训练配方，覆盖 8 大支柱、9 种模态和从 <500M 到 100B+ 的规模区间。每条观察强制要求 source_url 与 locator，并按 T1–T5 认知层级区分证据强度；YAML 边表编译为 SQLite/ggraph.json 供冲突检查与谱系追溯。提供 REST API、Scalar 文档、CLI、MCP server（stdio 与远程 HTTP）与静态部署到 Cloudflare Pages。需 Node.js 22.12+，知识库内容为 CC0 1.0，软件贡献为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 360 个技术条目均引用可验证一手来源（arXiv/DOI/开源代码库），共 1,121 条经在线验证的出处
- T1–T5 证据分级区分受控消融、生产采用、经验之谈与未验证假设
- MCP server 暴露 15 个只读工具（搜索/推荐/栈冲突检查/谱系追溯/症状诊断等）
- 编译为单文件 edge bundle（约 506 KB gzipped），静态部署无外部数据库延迟

## 适用场景

- 为预训练实验前查找某技术在不同规模区间的适用性与已知冲突
- 通过 MCP 让 AI agent 检索技术规格、诊断训练症状（如 loss spike）
- 按实验室档案了解加速器集群与互连拓扑的公开信息
- 引用 Zenodo DOI 作为可归档的技术综述资料源

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L7: A Markdown-first, agent-optimized index and lite-graph of foundation model pre-training techniques—from classic foun
> L11: - **360** primary-source pre-training technique specs (clean-room prose, code-vs-paper gotchas, knobs, 100-step smo
> L38: - **Agent-native speed:** Static `/api/v1/manifest.json`, `/api/v1/index.jsonl`, `/api/v1/graph.json`, `/llms.txt`,

## 星数曲线

```mermaid
xychart-beta
    title "Sudhendra/pretrain-index 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 334 --> 1981
    line [471, 1623, 1729, 1767, 1794, 1808, 1817, 1824, 1841, 1844, 1844]
```

2026-12-21 471 → 2027-01-02 1,844（+1,373）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2c801d76ce33` · [字段定义](../../DATASET.md)*
