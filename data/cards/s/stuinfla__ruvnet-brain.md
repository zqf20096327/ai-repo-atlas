# stuinfla/ruvnet-brain

⭐ 87 · JavaScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/stuinfla/ruvnet-brain) · [官网](https://isovision.ai/ruvnet-brain/) · 个人维护

**为 Claude Code/Codex 提供 RuvNet 生态源码溯源检索的知识库插件**

基于 rUv 的 RuvNet 生态（RuVector/RVF、Ruflo、AgentDB、RuLake、SPARC 等）公开源码与文档构建的本地知识包，通过 search_ruvnet MCP 工具向 Claude Code/Codex 供检索结果，返回带仓库与文件路径的源码证据，并区分设计文档与实现代码。附带本地控制台（RNBC）检查安装环境与更新。安装需 Node.js 18+，本地检索不依赖外部 embedding API；hook 交付与可选执行器取决于宿主环境。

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

- search_ruvnet MCP 工具返回带仓库/文件路径的源码证据
- 本地 RVF 知识存储 + BM25 与向量检索 + cross-encoder 重排
- 本地检索无需外部 embedding API 或 API key
- RNBC 控制台检查环境、管理协调更新（每日 03:30 计划任务）

## 适用场景

- 在 Claude Code 中查找 RuvNet 生态合适组件及其实现位置
- 让编码助手基于真实源码而非记忆的 API 工作
- 检索 RVF 向量存储等机制的具体实现并要求引用出处
- 通过 /brain-build 以结构化契约执行有边界的构建任务

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L44: - **A local knowledge bundle** built from public RuvNet source and documentation, with
> L47:  `search_ruvnet` MCP tool, skills and lifecycle hooks that encourage source-grounded work.

## 星数曲线

```mermaid
xychart-beta
    title "stuinfla/ruvnet-brain 星数(近 12 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 76 --> 88
    line [79, 80, 82, 77, 83, 84, 85, 84, 85, 86, 87, 87]
```

2026-10-29 79 → 2026-12-01 87（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5ce299c0d013` · [字段定义](../../DATASET.md)*
