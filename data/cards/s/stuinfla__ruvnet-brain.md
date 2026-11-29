# stuinfla/ruvnet-brain

⭐ 86 · JavaScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/stuinfla/ruvnet-brain) · [官网](https://isovision.ai/ruvnet-brain/) · 个人维护

**为 Claude Code 提供的 RuvNet 技术栈本地知识库与检索插件**

从 RuvNet 生态（RuVector/RVF、Ruflo、AgentDB、SPARC 等）公开源码构建的本地知识包，通过一个 MCP 工具 search_ruvnet 供 Claude Code 和 Codex 检索源码片段、实现体、符号与能力卡片，使编码助手依据真实源码回答而非凭记忆作答。本地检索无需外部 embedding API；附带本地控制台（RNBC）查看安装环境、协调更新器与 --doctor 诊断命令。要求 Node.js 18+ 和已安装的 Claude Code 或 Codex。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 MCP 工具 search_ruvnet 提供带仓库/文件路径标签的源码证据检索
- 本地知识包含 210 个公开存储、176,584 个源码片段（4.6.0 基线）
- 本地检索无需外部 embedding API 或 API key
- RNBC 控制台、--doctor 诊断与协调更新器（ruvnet-brain-update）

## 适用场景

- 让 Claude Code 在使用 RuvNet 组件开发时引用真实源码实现
- 按需求描述查找 RuvNet 生态中合适的构件及其 API 位置
- 查看安装环境实际状态并保持知识包与工具更新

## 场景标签

`RAG` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L44: - **A local knowledge bundle** built from public RuvNet source and documentation, with
> L47:  `search_ruvnet` MCP tool, skills and lifecycle hooks that encourage source-grounded work.
> L72: Local knowledge retrieval does not require an external embedding API or its API key.

## 星数曲线

```mermaid
xychart-beta
    title "stuinfla/ruvnet-brain 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29"]
    y-axis "stars" 76 --> 87
    line [78, 79, 80, 82, 77, 83, 84, 85, 84, 85, 86]
```

2026-10-27 78 → 2026-11-29 86（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `3d9759056549` · [字段定义](../../DATASET.md)*
