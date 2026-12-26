# nikolai-vysotskyi/trace-mcp

⭐ 216 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nikolai-vysotskyi/trace-mcp) · [官网](https://trace-mcp.com) · 个人维护

**面向 AI 编程 agent 的框架感知代码索引 MCP 服务器**

trace-mcp 对代码库一次性构建框架感知的依赖图（91 个框架集成、81 种语言、183 个工具），通过 MCP 协议提供给 Claude Code、Cursor、Codex 等客户端，使 agent 以预计算结构替代反复读取文件，README 称审查 PR 的输入 token 减少 86.9%（60 个 PR 中位数）。附带 one-shot runner（单次模型调用生成并校验补丁）与桌面版 GPU 图谱浏览器，另可索引 Obsidian/Logseq 等笔记库。代码留在本地，MIT 许可。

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

- 一次性构建代码依赖图并经 MCP 提供给任意客户端，减少 agent 重复读文件
- 框架感知边：跨 PHP/Vue/迁移/DI 追踪变更影响（get_change_impact）
- 代码关联的决策记忆与跨会话检索（query_decisions / search_sessions / get_wake_up）
- 提供 macOS/Windows 安装包与 npm 全局安装

## 适用场景

- 让 Claude Code 或 Cursor 在大型代码库中以更少 token 完成审查与修改
- 回答'改动这个模型会影响什么'类的跨语言影响分析
- 把 Obsidian/Logseq 笔记库纳入同一套图谱检索
- 用 one-shot runner 以单次模型调用执行明确定义的任务

## 场景标签

`编码 Agent` `知识图谱` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L5:  WORKS WITH &nbsp;&middot;&nbsp; Claude Code &nbsp;&middot;&nbsp; Cursor &nbsp;&middot;&nbsp; Codex &nbsp;&middot;&n
> L70: trace-mcp builds a framework-aware graph of your codebase **once**, then serves it through MCP so the agent reasons

## 星数曲线

```mermaid
xychart-beta
    title "nikolai-vysotskyi/trace-mcp 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-17", "2026-12-23", "2026-12-26"]
    y-axis "stars" 203 --> 217
    line [204, 206, 205, 209, 210, 211, 216]
```

2026-11-19 204 → 2026-12-26 216（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `35371461c947` · [字段定义](../../DATASET.md)*
