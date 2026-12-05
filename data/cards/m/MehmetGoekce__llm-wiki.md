# MehmetGoekce/llm-wiki

⭐ 174 · MIT · 推送 2026-12-02 · [GitHub](https://github.com/MehmetGoekce/llm-wiki) · 个人维护

**用 Claude Code 搭建并维护个人知识 Wiki 的插件**

实现 Karpathy 的 LLM Wiki 构想：以 Claude Code 为 LLM 大脑、Logseq 或 Obsidian 为 Wiki UI，通过 /llm-wiki 系列命令让 Claude 读取原始来源、抽取事实、建立交叉引用并保持一致性。核心机制是 L1/L2 缓存式架构：L1 为每会话自动加载的规则记忆（git 排除，可存密钥），L2 为按需查询的 Wiki 深层知识。提供 ingest、query、prune、lint 等命令，含 schema、Access-Log 与 LRU 式归档。安装方式为 Claude Code 插件市场，或复制 SKILL.md 的手动方式；测试于 Claude Code 2.1.296。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- L1/L2 双层缓存架构：会话自动加载规则 + 按需查询深层知识
- /llm-wiki ingest 单次来源更新 5-15 页并自动交叉引用
- lint 检查 13 条规则：孤页、过期内容、断链、密钥泄漏等
- 两阶段查询：hub 索引路由 + 溯源合成回答，附 Access-Log

## 适用场景

- 把零散笔记和来源喂给 Claude，沉淀成结构化互联 Wiki
- 在 Logseq 或 Obsidian 中维护由 LLM 增量更新的知识库
- 定期 lint 清理孤页、过期断言与密钥泄漏

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L9: Build Karpathy's LLM Wiki with Claude Code. Two-layer cache architecture (L1/L2). Supports Logseq and Obsidian.
> L25: Everyone loved the concept. Almost nobody built one. The gist describes *what* to build, not *how* to wire it up wi
> L29: - **5-minute setup.** Install the plugin, run `/llm-wiki setup`, and you have a schema, namespaces, and git trackin

## 星数曲线

```mermaid
xychart-beta
    title "MehmetGoekce/llm-wiki 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05"]
    y-axis "stars" 147 --> 176
    line [154, 149, 163, 165, 168, 169, 170, 171, 172, 173, 174, 174]
```

2026-11-02 154 → 2026-12-05 174（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1ef32671a489` · [字段定义](../../DATASET.md)*
