# stuinfla/ruvnet-brain

⭐ 90 · JavaScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/stuinfla/ruvnet-brain) · [官网](https://isovision.ai/ruvnet-brain/) · 个人维护

**为 Claude Code 提供 RuvNet 生态源码溯源检索的知识插件**

基于 rUv 的 RuvNet 生态（RuVector/RVF、Ruflo、AgentDB、SPARC 等 21 个构件）公共源码构建的本地知识包，通过 Claude Code/Codex 插件暴露一个 search_ruvnet MCP 工具，检索时结合路由、词法与向量通道及 cross-encoder 重排，返回带仓库/路径标签的源码证据。附本地控制面板 RNBC 检查安装环境，提供 --doctor 诊断。本地检索不需外部 embedding API；需 Node.js 22+ 与已安装的 Claude Code 或 Codex。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 MCP 工具 search_ruvnet 提供带仓库/文件路径的源码证据
- 本地 RVF 知识包，词法+向量检索+cross-encoder 重排，无需外部 embedding API
- npx 临时运行模式（--mcp/--ask）零安装执行单次查询
- RNBC 本地控制面板与 --doctor 环境诊断、更新收据

## 适用场景

- 让 Claude Code 在用 RuvNet 栈开发时引用真实源码而非凭记忆写 API
- 用自然语言查找 RuvNet 生态中满足某需求的构件及其实现位置
- 对比 RuvNet 中模型路由等不同方案的取舍并给出证据

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L44: - **A local knowledge bundle** built from public RuvNet source and documentation, with
> L46: - **A coding companion** delivered through native Claude Code and Codex plugins: the
> L142: and retrieval lanes, reranks candidates and returns source evidence through MCP. The coding

## 星数曲线

```mermaid
xychart-beta
    title "stuinfla/ruvnet-brain 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 83 --> 91
    line [84, 85, 84, 85, 86, 87, 88, 89, 88, 90, 90]
```

2026-11-20 84 → 2026-12-19 90（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `678df74386da` · [字段定义](../../DATASET.md)*
