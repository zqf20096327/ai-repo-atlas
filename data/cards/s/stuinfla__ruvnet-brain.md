# stuinfla/ruvnet-brain

⭐ 92 · JavaScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/stuinfla/ruvnet-brain) · [官网](https://isovision.ai/ruvnet-brain/) · 个人维护

**为 Claude Code/Codex 用户提供源码溯源的 RuvNet 技术栈知识库**

面向使用 Reuven Cohen（rUv）RuvNet 生态（RuVector/RVF、Ruflo、AgentDB、SPARC 等）的开发者的知识伴侣：将公开源码与文档索引为本地签名知识包，通过 MCP 工具 search_ruvnet 在 Claude Code/Codex 中返回带仓库与文件路径的证据；检索结合路由、词法/向量通道与跨编码器重排，并支持能力卡片与 AgentDB 项目上下文记录。本地检索不需外部 embedding API 密钥；另提供本地控制台（RNBC）、--doctor 自检与 npx 临时运行模式。需 Node.js 22.22.2+。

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

- search_ruvnet MCP 工具返回带仓库/路径标注的源码证据
- 本地知识检索不依赖外部 embedding API 及密钥
- RNBC 本地控制台检查安装环境与实际执行记录
- 支持 --mcp/--ask 临时运行，零宿主改动

## 适用场景

- 为基于 RuvNet 栈的开发查找组件及其实现位置
- 要求助手引用真实源码来解释 Ruflo/RVF 等机制
- 在编码助手中保持面向真实源码而非记忆中的 API

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L44: - **A local knowledge bundle** built from public RuvNet source and documentation, with
> L47:  `search_ruvnet` MCP tool, skills and lifecycle hooks that encourage source-grounded work.
> L141: Public source is indexed into local RVF stores. At query time, the reader combines routing

## 星数曲线

```mermaid
xychart-beta
    title "stuinfla/ruvnet-brain 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 84 --> 93
    line [85, 86, 87, 88, 89, 88, 90, 91, 92, 92]
```

2026-11-28 85 → 2026-12-27 92（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e8daa9499d25` · [字段定义](../../DATASET.md)*
