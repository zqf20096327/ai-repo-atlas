# yoloshii/ClawMem

⭐ 216 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yoloshii/ClawMem) · 个人维护

**给 AI 编码代理提供的本地记忆层，无需云服务与 API key**

运行在本地的代理记忆层：将 markdown 笔记、项目文档、会话记录转为持久记忆，通过 BM25+向量+RRF+重排的混合检索、复合评分（时间衰减、置信度、共激活强化）、语义/时间/因果多图遍历与自演化记忆笔记来提供上下文。集成路径包括 Claude Code hooks、MCP server、OpenClaw 原生插件、Hermes MemoryProvider 插件，各路径写入同一本地 SQLite 库。TypeScript/Bun 实现，MIT 许可，支持 Claude Code/ChatGPT/Slack 等对话导出导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：BM25+向量+RRF 融合+查询扩展+cross-encoder 重排
- 四条集成路径（hooks/MCP/OpenClaw/Hermes）共享同一本地 SQLite 记忆库
- 本地 GGUF 观察模型从会话转录中抽取决策、偏好、里程碑
- 提示注入防护与矛盾检测、跨实体合并防护

## 适用场景

- 让 Claude Code 会话跨会话保留决策与偏好记忆
- 多代理（OpenClaw/Hermes）共享同一项目记忆库
- 导入历史对话导出并挖掘结构化事实

## 场景标签

`Agent 记忆` `编码 Agent` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L5: **On-device memory for Claude Code, OpenClaw, Hermes, and AI agents.** Retrieval-augmented search, hooks, and an MCP
> L9: Integrates via Claude Code hooks, an MCP server (works with any MCP-compatible client), a native OpenClaw plugin, or
> L11: TypeScript on Bun. MIT License.

## 星数曲线

```mermaid
xychart-beta
    title "yoloshii/ClawMem 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-13", "2026-12-15", "2026-12-28", "2026-12-31"]
    y-axis "stars" 211 --> 217
    line [212, 214, 215, 216, 216]
```

2026-11-23 212 → 2026-12-31 216（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a68471f09bcf` · [字段定义](../../DATASET.md)*
