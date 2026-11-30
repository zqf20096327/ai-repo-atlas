# stuinfla/ruvnet-brain

⭐ 87 · JavaScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/stuinfla/ruvnet-brain) · [官网](https://isovision.ai/ruvnet-brain/) · 个人维护

**给 Claude Code/Codex 接入 rUv 生态源码检索的本地知识包**

基于 RuvNet（RuVector/RVF、Ruflo、AgentDB 等）公开源码与文档构建的本地知识包，通过 `search_ruvnet` MCP 工具向 Claude Code/Codex 提供带仓库与文件路径标注的源码证据检索，配合技能、hooks 与本地控制台（RNBC）检查安装环境与更新。检索结合词法与向量通道及重排，本地检索不依赖外部嵌入 API。安装需 Node.js 18+，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 MCP 工具 `search_ruvnet` 返回带仓库/路径标签的源码证据
- 本地 RVF 知识库，检索无需外部嵌入 API 或其 key
- npx 一行安装与 `--mcp`/`--ask` 临时运行模式
- RNBC 控制台检查环境、管理协调更新（每日 03:30 计划任务）

## 适用场景

- 在 Claude Code 中按需求描述查找 RuvNet 生态合适的构建块
- 让助手引用真实源码解释 Ruflo/RVF/AgentDB 的实现机制
- 查看本地安装组件状态并执行协调更新

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L44: - **A local knowledge bundle** built from public RuvNet source and documentation, with
> L46: - **A coding companion** delivered through native Claude Code and Codex plugins: the
> L141: Public source is indexed into local RVF stores. At query time, the reader combines routing

## 星数曲线

```mermaid
xychart-beta
    title "stuinfla/ruvnet-brain 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30"]
    y-axis "stars" 76 --> 88
    line [78, 79, 80, 82, 77, 83, 84, 85, 84, 85, 86, 87]
```

2026-10-28 78 → 2026-11-30 87（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7791efc5fede` · [字段定义](../../DATASET.md)*
