# nikolai-vysotskyi/trace-mcp

⭐ 218 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/nikolai-vysotskyi/trace-mcp) · [官网](https://trace-mcp.com) · 个人维护

**为 AI agent 提供代码库索引的 MCP 服务器，减少重复读取**

trace-mcp 将代码库一次性构建为框架感知的依赖图（91 个框架集成、81 种语言、183 个工具），通过 MCP 协议提供给 agent，替代每轮重复读文件与遍历依赖的行为；提供变更影响分析、决策记忆、跨会话检索等查询工具，并把 markdown 知识库（Obsidian/Logseq/MD）作为对等索引域。代码保留本地，MIT 许可。安装方式包括 macOS .dmg、Windows .exe 与 npm 全局安装；另提供桌面 GPU 图谱浏览器与一次性任务 runner（构建任务包后单次模型调用并校验补丁）。README 附带其自测基准的方法、数值与局限说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 向 agent 提供预计算的框架感知代码依赖图
- 183 个工具覆盖变更影响、决策记忆、会话检索等查询
- 代码索引保留本地，同时支持 markdown 知识库索引
- 提供桌面 GPU 图谱浏览器与 oneshot 单次调用 runner

## 适用场景

- 让 agent 审查 PR 时降低上下文 token 消耗
- 查询修改某模型/符号会影响哪些跨语言文件
- 在长会话中复用历史决策与过往会话检索结果

## 场景标签

`编码 Agent` `知识图谱` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: trace-mcp indexes what your agent keeps re-reading, and serves the answer instead. Context to review one pull reques
> L70: trace-mcp builds a framework-aware graph of your codebase **once**, then serves it through MCP so the agent reasons
> L5:  WORKS WITH &nbsp;&middot;&nbsp; Claude Code &nbsp;&middot;&nbsp; Cursor &nbsp;&middot;&nbsp; Codex &nbsp;&middot;&n

## 星数曲线

```mermaid
xychart-beta
    title "nikolai-vysotskyi/trace-mcp 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 203 --> 219
    line [204, 206, 205, 209, 210, 211, 216, 218]
```

2026-11-20 204 → 2026-12-27 218（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `af4e5678e89c` · [字段定义](../../DATASET.md)*
